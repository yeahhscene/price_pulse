# PricePulse - Amazon Price Tracker Bot 📈

A real-time Amazon price tracking system with Telegram bot integration and an interactive web dashboard. Get instant notifications when prices drop or reach your target price!

## 🎯 Features

- **Real-time Price Monitoring** — Continuously tracks Amazon product prices every 60 seconds
- **Telegram Bot Interface** — Easy-to-use commands to add products, set price targets, and view history
- **Instant Alerts** — Get notified on Telegram when prices drop or reach your target price
- **Interactive Dashboard** — Beautiful web interface with live price charts and analytics
- **Price History Charts** — Visualize price trends over time with interactive graphs
- **Multi-product Tracking** — Monitor multiple products simultaneously
- **Admin Dashboard** — View all tracked products and system statistics
- **User-specific Tracking** — Each user can track their own products privately
- **Performance Analytics** — Track lowest prices, price changes, and monitoring statistics
- **Anti-bot Protection** — User-Agent rotation to avoid blocking

## 🛠️ Tech Stack

### Backend
- **Python** — Core language
- **Flask** — REST API and web server
- **Telebot** — Telegram bot library
- **BeautifulSoup** — Web scraping
- **Requests** — HTTP client
- **SQLite3** — Database
- **Threading** — Concurrent price monitoring

### Frontend
- **HTML5** — Page structure
- **CSS3** — Custom styling with dark theme
- **JavaScript** — DOM manipulation and interactivity
- **Chart.js** — Price history visualization

### Deployment
- **Render** — Cloud hosting (optional)
- Works on any Python-capable server

## 📋 Requirements

```bash
pip install -r requirements.txt
```

**Main dependencies:**
- Python 3.8+
- Flask
- pyTelegramBotAPI
- BeautifulSoup4
- Requests
- SQLite3 (built-in)

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/yeahhscene/price_pulse.git
cd price_pulse
```

### 2. Create Virtual Environment (Optional but Recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create an `.env` file in the project root:
```
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
DASHBOARD_URL=http://localhost:10000
PORT=10000
```

Get your Telegram bot token from [BotFather](https://t.me/botfather)

### 5. Run the Application
```bash
python main.py
```

The dashboard will be available at: `http://localhost:10000`

## 📖 Usage

### Telegram Bot Commands

| Command | Description |
|---------|-------------|
| `/start` | Start the bot and see main menu |
| `/track` | Add an Amazon product to track |
| `/list` | View all your tracked products |
| `/dashboard` | Open web dashboard |
| `/setprice <id> <amount>` | Set target price for a product |

### Web Dashboard Features

1. **Product Grid** — View all tracked products with current prices
2. **Price Charts** — Click any product to see price history
3. **Statistics** — Total products, users, lowest deals, price checks
4. **Real-time Updates** — Auto-refresh every 60 seconds
5. **Delete Products** — Remove products from tracking

### Telegram Bot Workflow

1. Send `/start` to activate the bot
2. Click "🔍 Track Price" and paste an Amazon product link
3. Bot scrapes the product info and starts monitoring
4. Set a target price with the "🎯 Set Target" button
5. Receive instant notifications when prices drop!

## 📁 Project Structure

```
price_pulse/
├── main.py                 # Main bot & Flask server
├── scrapper.py             # Amazon web scraping logic
├── database.py             # Database initialization
├── dashboard.html          # Web dashboard interface
├── index.html              # History page
├── requirements.txt        # Python dependencies
├── tracker.db              # SQLite database (auto-created)
└── README.md              # This file
```

## 🔄 How It Works

### Price Monitoring Flow

```
1. User sends Amazon link to Telegram bot
   ↓
2. Bot extracts product info using BeautifulSoup
   ↓
3. Product stored in SQLite with initial price
   ↓
4. Background daemon monitors prices every 60 seconds
   ↓
5. If price drops: Send alert to user
   ↓
6. If target reached: Send special notification
   ↓
7. Data logged for history and analytics
```

### Architecture

```
┌─────────────────────────────────────────┐
│         Telegram Bot Users              │
└────────┬────────────────────────────────┘
         │
    ┌────▼─────────────────────────────────┐
    │   Flask Server + Telebot             │
    │   - Handle commands                  │
    │   - Web scraping                     │
    │   - User management                  │
    └────┬───────────────────┬─────────────┘
         │                   │
    ┌────▼────┐         ┌────▼────────┐
    │ SQLite   │         │  Web        │
    │ Database │         │  Dashboard  │
    └──────────┘         └─────────────┘
         ▲
         │
    ┌────┴──────────────┐
    │ Price Monitor     │
    │ (Background       │
    │  Thread)          │
    └───────────────────┘
```

## 🔐 Security

- **No hardcoded secrets** — Uses environment variables
- **SQL Injection Prevention** — Uses parameterized queries
- **Anti-bot Protection** — Rotates User-Agent headers
- **Rate Limiting** — Respects Amazon's server limits
- **User Privacy** — Each user's data is isolated

## 📊 Database Schema

### Products Table
```
- id: INTEGER PRIMARY KEY
- user_id: INTEGER (Telegram user ID)
- product_name: TEXT
- current_price: INTEGER
- url: TEXT
- target_price: INTEGER
```

### Price Logs Table
```
- id: INTEGER PRIMARY KEY
- product_id: INTEGER (Foreign Key)
- price: INTEGER
- timestamp: DATETIME
```

## 🌐 Deployment

### Deploy to Render (Free)

1. Push your code to GitHub
2. Go to [Render Dashboard](https://dashboard.render.com)
3. Create new Web Service
4. Connect your GitHub repo
5. Set environment variables
6. Deploy!

### Deploy to Heroku

```bash
heroku create your-app-name
heroku config:set TELEGRAM_BOT_TOKEN=your_token
git push heroku main
```

### Deploy Locally

Simply run `python main.py` on your computer/server

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Bot not responding | Check TELEGRAM_BOT_TOKEN in .env |
| Can't scrape prices | Amazon may have updated HTML selectors |
| Database locked | Restart the application |
| Dashboard not loading | Ensure Flask is running on correct port |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

**yeahhscene**

- GitHub: [@yeahhscene](https://github.com/yeahhscene)
- Project: [price_pulse](https://github.com/yeahhscene/price_pulse)

## 🙏 Acknowledgments

- BeautifulSoup for web scraping
- Telebot for Telegram integration
- Chart.js for price visualization
- Amazon for product data

## 📞 Support

If you encounter any issues or have suggestions, please:
1. Check the [GitHub Issues](https://github.com/yeahhscene/price_pulse/issues)
2. Create a new issue with detailed description
3. Include error messages and steps to reproduce

---

**Built with ❤️ for bargain hunters everywhere!**
