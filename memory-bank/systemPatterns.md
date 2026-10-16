# System Patterns

## Architecture Overview
The project follows a modular architecture with clear separation of concerns:
- **Scraper Module**: Handles web scraping logic for SCPI platforms
- **Configuration Module**: Manages configuration through JSON files
- **Data Handling Module**: Uses dataclasses for structured data processing
- **Testing Module**: Contains test scenarios for multiple SCPI sources

## Key Technical Decisions
- **Headless Browser**: Uses ChromeDriver in headless mode for web scraping
- **Configuration Management**: Centralized configuration through `scraper_config.json`
- **Data Modeling**: Leverages Python dataclasses for type-safe data handling
- **Modular Design**: Separation of scraping logic, configuration, and testing

## Design Patterns
- **Strategy Pattern**: For handling different SCPI platform scraping strategies
- **Singleton Pattern**: For managing the ChromeDriver instance
- **Factory Pattern**: For creating scraper instances based on configuration

## Component Relationships
- The main entry point (`main.py`) orchestrates the scraping process
- `scpi_scraper.py` contains the core scraping implementation
- `scraper_config.json` provides configuration parameters
- `test_multiple_scpi.py` contains test scenarios for validation
