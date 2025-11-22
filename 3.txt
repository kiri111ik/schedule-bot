package main

import (
	"encoding/json"
	"fmt"
	"log"
	"os"
	"strings"

	tgbotapi "github.com/go-telegram-bot-api/telegram-bot-api/v5"
	"github.com/joho/godotenv"
)

type ScheduleItem struct {
	Subject string
	Time    string
	Day     string
	Week    string
}

var schedules = make(map[int64][]ScheduleItem)

const scheduleFile = "schedules.json"

func main() {
	err := godotenv.Load()
	if err != nil {
		log.Fatal("Ошибка при загрузке .env")
	}
	loadSchedules()
	bot, err := tgbotapi.NewBotAPI(os.Getenv("BOT_TOKEN"))
	if err != nil {
		log.Panic(err)
	}
	setupCommands(bot)
	bot.Debug = true
	log.Printf("Бот %s запущен", bot.Self.UserName)
	u := tgbotapi.NewUpdate(0)
	u.Timeout = 60
	updates := bot.GetUpdatesChan(u)
	for update := range updates {
		if update.Message != nil {
			handleMessage(update, bot)
		}
	}
}

func handleMessage(update tgbotapi.Update, bot *tgbotapi.BotAPI) {
	userID := update.Message.From.ID
	chatID := update.Message.Chat.ID
	text := update.Message.Text
	msg := tgbotapi.NewMessage(chatID, "")
	switch text {
	case "/start":
		msg.Text = "Привет! Я бот для расписания. Ты можешь сделать расписание, посмотреть его. Добавить домашку. Напиши:\n" +
			"/help - чтобы ознакомится с функциями"
		msg.ReplyMarkup = createMainKeyboard()
	case "/help", "ℹ️ Помощь":
		msg.Text = "Доступные команды:\n" +
			"/create - добавить предмет в расписание\n" +
			"/view - посмотреть всё расписание\n" +
			"/delete_item - удалить конкретный предмет\n" +
			"/delete - удалить всё расписание"
	case "/create", "➕ Добавить предмет":
		msg.Text = "Чтобы добавить предмет, напиши в формате:\n" +
			"<день> <время> <неделя> <предмет>\n\n" +
			"Неделя: чет, нечет или обе\n\n" +
			"Примеры:\n" +
			"понедельник 09:00 чет Математика\n" +
			"вт 10.30 нечет Физика\n" +
			"среда 11.30-13.00 обе Программирование\n\n"
	case "/view", "📅 Посмотреть расписание":
		showSchedule(userID, chatID, bot)
		return
	case "/delete_item", "🗑️ Удалить предмет":
		showItemsForDeletion(userID, chatID, bot)
		return
	case "/delete", "❌ Удалить расписание":
		deleteSchedule(userID, chatID, bot)
		return
	case "841-22", "84122", "841 22":
		schedules[userID] = getGroupSchedule()
		saveSchedules()
		msg.Text = "🎉 Загружено расписание группы 841-22!\n\n" +
			"Теперь используй '📅 Посмотреть расписание' чтобы увидеть его\n" +
			"Можешь добавлять свои предметы через '➕ Добавить предмет'"
		msg.ReplyMarkup = createMainKeyboard()
	default:
		if isNumber(text) {
			deleteScheduleItem(userID, chatID, text, bot)
			return
		}
		handleAddSchedule(userID, chatID, text, bot)
		return
	}
	bot.Send(msg)
}

func isNumber(text string) bool {
	for _, char := range text {
		if char < '0' || char > '9' {
			return false
		}
	}
	return text != ""
}

func handleAddSchedule(userID int64, chatID int64, text string, bot *tgbotapi.BotAPI) {
	parts := strings.Split(text, " ")
	if len(parts) < 4 {
		msg := tgbotapi.NewMessage(chatID, "Неверный формат! Используй:\n<день> <время> <неделя> <предмет>\n\n"+
			"Неделя: чет, нечет, обе\n"+
			"Например: понедельник 09:00 чет Математика\n"+
			"вторник 10:30 обе Физика")
		bot.Send(msg)
		return
	}
	day := parts[0]
	time := parts[1]
	weekInput := parts[2]
	subject := strings.Join(parts[3:], " ")
	weekMap := map[string]string{
		"чет":   "even",
		"нечет": "odd",
		"обе":   "both",
	}
	weekType, exists := weekMap[weekInput]
	if !exists {
		msg := tgbotapi.NewMessage(chatID, "❌ Неверный тип недели! Используй: чет, нечет или обе")
		bot.Send(msg)
		return
	}
	newItem := ScheduleItem{
		Subject: subject,
		Time:    time,
		Day:     day,
		Week:    weekType,
	}
	schedules[userID] = append(schedules[userID], newItem)
	saveSchedules()
	weekNames := map[string]string{
		"even": "четная неделя",
		"odd":  "нечетная неделя",
		"both": "обе недели",
	}
	msg := tgbotapi.NewMessage(chatID, fmt.Sprintf("✅ Добавлено в расписание:\n📅 День: %s\n⏰ Время: %s\n🗓️ Неделя: %s\n📚 Предмет: %s",
		day, time, weekNames[weekType], subject))
	bot.Send(msg)
}

func showSchedule(userID int64, chatID int64, bot *tgbotapi.BotAPI) {
	userSchedule := schedules[userID]
	if len(userSchedule) == 0 {
		msg := tgbotapi.NewMessage(chatID, "📭 У тебя пока нет расписания. Используй /create чтобы добавить предметы.")
		bot.Send(msg)
		return
	}
	var result strings.Builder
	result.WriteString("📚 Твое расписание:\n\n")
	days := make(map[string][]ScheduleItem)
	for _, item := range userSchedule {
		days[item.Day] = append(days[item.Day], item)
	}
	daysOrder := []string{"понедельник", "вторник", "среда", "четверг", "пятница", "суббота", "воскресенье"}
	for _, day := range daysOrder {
		if items, exists := days[day]; exists {
			result.WriteString(fmt.Sprintf("**%s**:\n", day))
			for _, item := range items {
				weekEmoji := map[string]string{
					"even": "🟣",
					"odd":  "🔴",
					"both": "⚪",
				}
				result.WriteString(fmt.Sprintf("%s  %s - %s\n", weekEmoji[item.Week], item.Time, item.Subject))
			}
			result.WriteString("\n")
		}
	}
	result.WriteString("```Недели:\n 🟣 - четная неделя\n 🔴 - нечетная неделя\n ⚪ - обе недели\n```")
	msg := tgbotapi.NewMessage(chatID, result.String())
	msg.ParseMode = "Markdown"
	bot.Send(msg)
}

func deleteSchedule(userID int64, chatID int64, bot *tgbotapi.BotAPI) {
	if len(schedules[userID]) == 0 {
		msg := tgbotapi.NewMessage(chatID, "У тебя и так нет расписания!")
		bot.Send(msg)
		return
	}
	delete(schedules, userID)
	saveSchedules()
	msg := tgbotapi.NewMessage(chatID, "Всё расписание удалено!")
	bot.Send(msg)
}

func setupCommands(bot *tgbotapi.BotAPI) {
	commands := tgbotapi.NewSetMyCommands(
		tgbotapi.BotCommand{Command: "start", Description: "Запустить бота"},
		tgbotapi.BotCommand{Command: "create", Description: "Добавить предмет"},
		tgbotapi.BotCommand{Command: "view", Description: "Посмотреть расписание"},
		tgbotapi.BotCommand{Command: "delete", Description: "Удалить расписание"},
		tgbotapi.BotCommand{Command: "help", Description: "Помощь"},
	)
	bot.Send(commands)
}

func createMainKeyboard() tgbotapi.ReplyKeyboardMarkup {
	return tgbotapi.NewReplyKeyboard(
		tgbotapi.NewKeyboardButtonRow(
			tgbotapi.NewKeyboardButton("📅 Посмотреть расписание"),
			tgbotapi.NewKeyboardButton("➕ Добавить предмет"),
		),
		tgbotapi.NewKeyboardButtonRow(
			tgbotapi.NewKeyboardButton("📚 Добавить домашку"),
			tgbotapi.NewKeyboardButton("🗑️ Удалить предмет"),
		),
		tgbotapi.NewKeyboardButtonRow(
			tgbotapi.NewKeyboardButton("❌ Удалить расписание"),
			tgbotapi.NewKeyboardButton("ℹ️ Помощь"),
		),
	)
}

func loadSchedules() {
	if _, err := os.Stat(scheduleFile); os.IsNotExist(err) {
		saveSchedules()
		return
	}
	data, err := os.ReadFile(scheduleFile)
	if err != nil {
		log.Printf("Ошибка чтения файла: %v", err)
		return
	}
	err = json.Unmarshal(data, &schedules)
	if err != nil {
		log.Printf("Ошибка парсинга JSON: %v", err)
	}
}

func saveSchedules() {
	data, err := json.MarshalIndent(schedules, "", "  ")
	if err != nil {
		log.Printf("Ошибка создания JSON: %v", err)
		return
	}
	err = os.WriteFile(scheduleFile, data, 0644)
	if err != nil {
		log.Printf("Ошибка записи файла: %v", err)
	}
}

func deleteScheduleItem(userID int64, chatID int64, text string, bot *tgbotapi.BotAPI) {
	itemNumber := 0
	_, err := fmt.Sscanf(text, "%d", &itemNumber)
	if err != nil {
		msg := tgbotapi.NewMessage(chatID, "❌ Неверный формат! Напиши номер предмета (1, 2, 3...)")
		bot.Send(msg)
		return
	}
	userSchedule := schedules[userID]
	if itemNumber < 1 || itemNumber > len(userSchedule) {
		msg := tgbotapi.NewMessage(chatID, fmt.Sprintf("❌ Неверный номер! У тебя всего %d предметов", len(userSchedule)))
		bot.Send(msg)
		return
	}
	itemToDelete := userSchedule[itemNumber-1]
	newSchedule := make([]ScheduleItem, 0)
	for i, item := range userSchedule {
		if i != itemNumber-1 {
			newSchedule = append(newSchedule, item)
		}
	}
	schedules[userID] = newSchedule
	saveSchedules()
	msg := tgbotapi.NewMessage(chatID, fmt.Sprintf("✅ Удален предмет: %s - %s (%s)",
		itemToDelete.Time, itemToDelete.Subject, itemToDelete.Day))
	bot.Send(msg)
}

func showItemsForDeletion(userID int64, chatID int64, bot *tgbotapi.BotAPI) {
	userSchedule := schedules[userID]
	if len(userSchedule) == 0 {
		msg := tgbotapi.NewMessage(chatID, "📭 У тебя пока нет расписания. Нечего удалять!")
		bot.Send(msg)
		return
	}
	var result strings.Builder
	result.WriteString("📋 Выбери предмет для удаления:\n\n")
	for i, item := range userSchedule {
		weekEmoji := map[string]string{
			"even": "🟣",
			"odd":  "🔴",
			"both": "⚪",
		}
		result.WriteString(fmt.Sprintf("%d. %s %s - %s (%s)\n",
			i+1, weekEmoji[item.Week], item.Time, item.Subject, item.Day))
	}
	result.WriteString("\nЧтобы удалить предмет, напиши его номер (1, 2, 3...)")
	msg := tgbotapi.NewMessage(chatID, result.String())
	bot.Send(msg)
}

func getGroupSchedule() []ScheduleItem {
	return []ScheduleItem{
		{Subject: "Программирование", Time: "09:40-11:10", Day: "вторник", Week: "even"},
		{Subject: "Программирование", Time: "11:20-12:50", Day: "вторник", Week: "both"},
		{Subject: "ТАИП", Time: "14:40-16:10", Day: "вторник", Week: "both"},
		{Subject: "Физ-ра", Time: "09:40-11:10", Day: "среда", Week: "both"},
		{Subject: "Вышмат", Time: "13:00-14:30", Day: "среда", Week: "odd"},
		{Subject: "Вышмат", Time: "14:40-16:10", Day: "среда", Week: "odd"},
		{Subject: "ПАХТ", Time: "14:40-16:10", Day: "среда", Week: "even"},
		{Subject: "Философия", Time: "16:20-17:50", Day: "среда", Week: "even"},
		{Subject: "Философия", Time: "11:20-12:50", Day: "четверг", Week: "even"},
		{Subject: "ПАХТ", Time: "11:20-12:50", Day: "четверг", Week: "odd"},
		{Subject: "Вышмат", Time: "13:00-14:30", Day: "четверг", Week: "even"},
		{Subject: "Право", Time: "13:00-14:30", Day: "четверг", Week: "odd"},
		{Subject: "Англ", Time: "14:40-16:10", Day: "четверг", Week: "even"},
		{Subject: "Право", Time: "14:40-16:10", Day: "четверг", Week: "odd"},
		{Subject: "Вышмат", Time: "16:20-17:50", Day: "четверг", Week: "odd"},
		{Subject: "Программирование", Time: "08:00-09:30", Day: "пятница", Week: "even"},
		{Subject: "ТАИП", Time: "09:40-11:10", Day: "пятница", Week: "odd"},
		{Subject: "ОС", Time: "09:40-11:10", Day: "пятница", Week: "even"},
		{Subject: "ОС", Time: "13:00-14:30", Day: "пятница", Week: "even"},
		{Subject: "ОС", Time: "14:40-16:10", Day: "пятница", Week: "even"},
	}
}
