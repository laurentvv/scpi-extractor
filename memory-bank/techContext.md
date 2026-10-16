# Technical Context

## Technologies Used
- **Programming Language**: Python 3.x
- **Web Scraping**: Selenium with ChromeDriver (headless mode)
- **Data Modeling**: Python dataclasses
- **Configuration Management**: JSON files (`scraper_config.json`)
- **Testing**: Python unit tests in `test_multiple_scpi.py`

## Development Setup
- **IDE**: Visual Studio Code
- **Version Control**: Git (repository: `https://github.com/laurentvv/scpi-extractor.git`)
- **Dependencies**: Managed through `requirements.txt`

## Technical Constraints
- Compliance with website terms of service
- Handling dynamic content loading
- Managing rate limiting and IP blocking
- Ensuring data extraction reliability across different SCPI platforms

## Dependencies
- `selenium` for browser automation
- `json` for configuration file handling
- `dataclasses` for structured data modeling
- `unittest` for test scenarios

## Tool Usage Patterns
- ChromeDriver in headless mode for scraping
- JSON configuration files for scraper parameters
- Dataclasses for type-safe data handling
- Unit tests for validation and reliability checks
