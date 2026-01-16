ERICORE

![image](https://github.com/user-attachments/assets/b72316db-f1e3-42fe-9b30-b7b15b29e7e4)


Telegram Signal Execution Core for MetaTrader 5

ERICORE is a professional-grade signal ingestion and execution engine that automatically converts Telegram trading signals (with a primary focus on XAUUSD / Gold) into fully validated, risk-managed trades on MetaTrader 5.

The project is designed as a Windows-native, standalone application with a modern GUI, extensive configuration options, and a robust execution core suitable for 24/7 VPS operation.

⸻

Core Philosophy

Signals are unstructured. Execution must not be.

ERICORE enforces a strict separation between:
	•	Signal ingestion (Telegram)
	•	Parsing and normalization
	•	Rule-based validation
	•	Risk management
	•	Trade execution (MT5)

Every step is deterministic, auditable, and configurable.

High-Level Architecture

Telegram
  │
  │  (Bot API or Telethon User Session)
  ▼
Signal Listener
  │
  ▼
Parser Engine
  │
  ▼
Rules & Filters
  │
  ▼
Risk Engine
  │
  ▼
Execution Queue
  │
  ▼
MT5 Bridge (EA)
  │
  ▼
MetaTrader 5 Terminal

Key Features

Telegram Signal Ingestion
	•	Supports Telegram Bot API (direct messages to a bot)
	•	Supports Telethon user sessions (passive reading of channels and groups)
	•	Multiple signal sources in parallel
	•	Source-specific parser profiles
	•	Per-source enable/disable control

Advanced Signal Parsing
	•	Regex-based parser profiles
	•	Symbol alias mapping (e.g. GOLD, XAU/USD → XAUUSD)
	•	Supports:
	•	Market orders
	•	Entry ranges
	•	Multiple take-profits (TP1…TPn)
	•	Parser confidence scoring
	•	Live “Parse Preview” in GUI (paste signal → see result)

Rule Engine (Pre-Trade Validation)
	•	Spread filtering
	•	Trading session filters (time/day)
	•	Entry price tolerance
	•	Max SL distance
	•	Max trades per day
	•	Max concurrent trades
	•	Duplicate signal prevention (hash-based deduplication)
	•	Dry-run / simulation mode

Risk Management Engine
	•	Fixed lot sizing
	•	Percentage risk per trade (SL-based)
	•	Min/Max lot enforcement
	•	Exposure limits
	•	Per-profile risk configurations
	•	Safety guards against oversized positions

MT5 Execution (EA Bridge)
	•	Trade execution delegated to a native MQL5 Expert Advisor
	•	Supports:
	•	Market orders
	•	SL / TP placement
	•	Magic number & comment tagging
	•	Communication via:
	•	File-based bridge (robust & simple)
	•	Optional HTTP polling (advanced)
	•	Full request/response validation
	•	Order execution feedback into GUI and logs

GUI (Desktop Application)
	•	Built with Qt (PySide6)
	•	Dark theme support
	•	Tray mode (run minimized)
	•	First-run setup wizard
	•	Profile-based configuration
	•	Live status dashboard
	•	Signal & trade history
	•	Real-time log viewer
	•	Emergency “Kill Switch” (disable trading instantly)

⸻

Configuration System

ERICORE uses a structured JSON configuration with support for multiple profiles.

Design Goals
	•	Human-readable
	•	GUI-driven (no manual editing required)
	•	Safe defaults
	•	Profile switching without restart

Configuration Domains
	•	Application behavior (theme, language, tray)
	•	Telegram connection (bot or user session)
	•	Signal sources
	•	Parser profiles
	•	Symbol mapping
	•	Execution settings
	•	Risk management
	•	Trading rules
	•	Notifications
	•	Logging & persistence

All configuration is stored locally and persists across restarts.

⸻

Persistence & Auditing

SQLite Database
	•	Signal history
	•	Trade requests
	•	Trade execution results
	•	Deduplication hashes
	•	Profile metadata

Logging
	•	Rotating log files
	•	Execution traceability
	•	Error diagnostics
	•	Parser debugging

Every trade decision can be reconstructed post-mortem.

⸻

Safety & Fail-Safes
	•	Trades are blocked if:
	•	No Stop Loss is present
	•	Spread exceeds limits
	•	Risk exceeds configured bounds
	•	Duplicate signal is detected
	•	Manual override via GUI
	•	Trading can be disabled instantly
	•	Application restarts do not lose state
	•	EA-level validation as final safeguard

⸻

Platform & Distribution
	•	Windows 10 / 11
	•	Standalone executable (no Python installation required)
	•	Designed for VPS operation
	•	Compatible with standard MetaTrader 5 installations
	•	Installer-based or portable deployment

⸻

Intended Audience

ERICORE is built for:
	•	Professional traders
	•	Signal automation developers
	•	Quantitative traders
	•	VPS-based trading setups
	•	Users who require transparency, control, and auditability

It is not a black-box trading bot.

⸻

Non-Goals
	•	No signal generation
	•	No strategy optimization
	•	No price prediction
	•	No account management
	•	No broker-specific logic beyond MT5 compliance

ERICORE executes signals — it does not create them.

⸻

Project Status
	•	Actively developed
	•	Modular architecture
	•	Designed for long-term extensibility

⸻

Naming

ERICORE = Eric (Idea for this Project) + Core
The execution core where signals become trades.

⸻

License

(To be defined)

