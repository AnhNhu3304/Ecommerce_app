# 🛍️ Ecommerce App

A comprehensive multi-platform e-commerce application built with Flutter for mobile and a Spring Boot backend API for server-side operations.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Database Setup](#database-setup)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### Mobile App (Flutter)
- Multi-platform support (iOS, Android, Web, Windows, macOS, Linux)
- User authentication and account management
- Product browsing and search functionality
- Shopping cart management
- Order placement and tracking
- Real-time notifications
- Product comments and ratings
- Address management
- Multiple payment options

### Backend API (Spring Boot)
- RESTful API endpoints
- User authentication & authorization
- Product catalog management
- Order processing
- Database operations
- Admin dashboard support
- Payment integration

## 🔧 Tech Stack

### Frontend
- **Framework**: Flutter
- **Language**: Dart
- **State Management**: Provider
- **HTTP Client**: Dio/HTTP
- **Local Storage**: Shared Preferences, Hive
- **Firebase**: Authentication, Messaging

### Backend
- **Framework**: Spring Boot
- **Language**: Java
- **Build Tool**: Maven
- **Database**: SQL (MySQL/PostgreSQL)
- **API**: RESTful API

### AI/ML Services
- **Object Detection**: YOLOv8
- **Sentiment Analysis**: Python-based ML model

## 📂 Project Structure

```
source/
├── api/                          # Spring Boot Backend
│   ├── src/main/java/           # Java source code
│   ├── src/main/resources/      # Configuration files
│   ├── pom.xml                  # Maven configuration
│   └── mvnw                     # Maven wrapper
│
├── app/                          # Flutter Mobile App
│   ├── lib/
│   │   ├── main.dart            # Entry point
│   │   ├── models/              # Data models
│   │   ├── providers/           # State management
│   │   ├── repositories/        # Data access layer
│   │   ├── services/            # Business logic
│   │   ├── ui/                  # UI screens and widgets
│   │   ├── globals/             # Global utilities
│   │   └── keys/                # Navigation keys
│   ├── android/                 # Android configuration
│   ├── ios/                     # iOS configuration
│   ├── web/                     # Web platform configuration
│   ├── windows/                 # Windows platform configuration
│   ├── macos/                   # macOS platform configuration
│   ├── linux/                   # Linux platform configuration
│   ├── pubspec.yaml             # Flutter dependencies
│   └── assets/                  # Images and animations
│
├── detect-api/                   # YOLOv8 Object Detection API
│   ├── app.py                   # Flask/FastAPI application
│   ├── Dockerfile               # Container configuration
│   └── requirements.txt          # Python dependencies
│
├── sentiment-api/                # Sentiment Analysis API
│   ├── app.py                   # Flask/FastAPI application
│   ├── Dockerfile               # Container configuration
│   └── requirements.txt          # Python dependencies
│
└── data.sql                      # Database initialization script
```

## 🚀 Getting Started

### Prerequisites

- **Flutter**: v3.0 or higher ([Download](https://flutter.dev/docs/get-started/install))
- **Java**: JDK 11 or higher
- **Maven**: 3.6+
- **Python**: 3.8+ (for AI/ML services)
- **Git**: v2.0+

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/CaiKey-17/Ecommerce-App.git
   cd Ecommerce-App
   ```

2. **Setup Backend (Spring Boot API)**
   ```bash
   cd source/api
   ./mvnw clean install
   ```

3. **Setup Mobile App (Flutter)**
   ```bash
   cd source/app
   flutter pub get
   ```

4. **Setup Python Services**
   ```bash
   # For Object Detection API
   cd source/detect-api
   pip install -r requirements.txt

   # For Sentiment Analysis API
   cd ../sentiment-api
   pip install -r requirements.txt
   ```

### Configuration

1. **Firebase Configuration (Mobile App)**
   - Update `google-services.json` in `source/app/android/app/`
   - Update `GoogleService-Info.plist` in `source/app/ios/Runner/`

2. **Backend Configuration**
   - Update database credentials in `application.properties`
   - Configure server port and API endpoints

3. **Environment Variables**
   - Set API base URL in mobile app configuration
   - Configure database connection strings

### Running the Application

#### Backend API
```bash
cd source/api
./mvnw spring-boot:run
```

#### Mobile App
```bash
cd source/app

# Run on iOS
flutter run -d ios

# Run on Android
flutter run -d android

# Run on Web
flutter run -d web

# Run on specific device
flutter devices  # List available devices
flutter run -d <device_id>
```

#### Python Services
```bash
# Object Detection API
cd source/detect-api
python app.py

# Sentiment Analysis API
cd source/sentiment-api
python app.py
```

### Database Setup

1. **Create database**
   ```bash
   mysql -u root -p
   CREATE DATABASE ecommerce_db;
   ```

2. **Initialize schema**
   ```bash
   mysql -u root -p ecommerce_db < source/data.sql
   ```

3. **Configure database connection** in backend `application.properties`

## 📚 API Documentation

### Available Endpoints

The backend provides RESTful API endpoints for:
- User management and authentication
- Product catalog operations
- Order processing
- Shopping cart management
- Comment and rating management
- Address management
- Admin operations

For detailed API documentation, refer to the Swagger/OpenAPI documentation (if available):
```
http://localhost:8080/swagger-ui.html
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📧 Contact

For questions or support, please reach out to [CaiKey-17](https://github.com/CaiKey-17)

---

**Last Updated**: November 2025

## Suggestions for a good README
Every project is different, so consider which of these sections apply to yours. The sections used in the template are suggestions for most open source projects. Also keep in mind that while a README can be too long and detailed, too long is better than too short. If you think your README is too long, consider utilizing another form of documentation rather than cutting out information.

## Name
Choose a self-explaining name for your project.

## Description
Let people know what your project can do specifically. Provide context and add a link to any reference visitors might be unfamiliar with. A list of Features or a Background subsection can also be added here. If there are alternatives to your project, this is a good place to list differentiating factors.

## Badges
On some READMEs, you may see small images that convey metadata, such as whether or not all the tests are passing for the project. You can use Shields to add some to your README. Many services also have instructions for adding a badge.

## Visuals
Depending on what you are making, it can be a good idea to include screenshots or even a video (you'll frequently see GIFs rather than actual videos). Tools like ttygif can help, but check out Asciinema for a more sophisticated method.

## Installation
Within a particular ecosystem, there may be a common way of installing things, such as using Yarn, NuGet, or Homebrew. However, consider the possibility that whoever is reading your README is a novice and would like more guidance. Listing specific steps helps remove ambiguity and gets people to using your project as quickly as possible. If it only runs in a specific context like a particular programming language version or operating system or has dependencies that have to be installed manually, also add a Requirements subsection.

## Usage
Use examples liberally, and show the expected output if you can. It's helpful to have inline the smallest example of usage that you can demonstrate, while providing links to more sophisticated examples if they are too long to reasonably include in the README.

## Support
Tell people where they can go to for help. It can be any combination of an issue tracker, a chat room, an email address, etc.

## Roadmap
If you have ideas for releases in the future, it is a good idea to list them in the README.

## Contributing
State if you are open to contributions and what your requirements are for accepting them.

For people who want to make changes to your project, it's helpful to have some documentation on how to get started. Perhaps there is a script that they should run or some environment variables that they need to set. Make these steps explicit. These instructions could also be useful to your future self.

You can also document commands to lint the code or run tests. These steps help to ensure high code quality and reduce the likelihood that the changes inadvertently break something. Having instructions for running tests is especially helpful if it requires external setup, such as starting a Selenium server for testing in a browser.

## Authors and acknowledgment
Show your appreciation to those who have contributed to the project.

## License
For open source projects, say how it is licensed.

## Project status
If you have run out of energy or time for your project, put a note at the top of the README saying that development has slowed down or stopped completely. Someone may choose to fork your project or volunteer to step in as a maintainer or owner, allowing your project to keep going. You can also make an explicit request for maintainers.
