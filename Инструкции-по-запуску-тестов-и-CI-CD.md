## 🔄 CI/CD (GitHub Actions)  

### 📌 Настройка CI/CD  
В проекте настроен автоматический процесс сборки и тестирования с использованием **GitHub Actions**.  

### 📌 Автоматическая сборка и тестирование  
При каждом **push** или **pull request** в ветку `master` выполняются следующие шаги:
1. Устанавливается **.NET 8**.
2. Скачиваются зависимости.
3. Запускаются юнит-тесты.

### 📌 Конфигурация GitHub Actions  
Файл `.github/workflows/dotnet-desktop.yml`:  
```yaml
name: .NET Core Desktop

on:
  push:
    branches: [ "master" ]
  pull_request:
    branches: [ "master" ]

jobs:
  build:
    runs-on: windows-latest
    steps:
    - name: Checkout
      uses: actions/checkout@v4

    - name: Install .NET Core
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: 8.0.x

    - name: Run tests
      run: dotnet test