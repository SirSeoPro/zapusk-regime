# PowerShell скрипт для запуска службы Regime по заданному списку устройств
1) Для запуска скрипта сохраняем скрипт в выбранную директорию (строго следим за кодировкой.  UTF-8).
2) Рядом создаём файл POS.txt в котором на каждой строке указываем имена устройств, на которых должна быть выполнена команда запуска службы.
3) Открываем PowerShell, от админа.
4) переходим в директорию скрипта cd path_to_script
5) Запускаем скрипт .\script_name.ps1
6) Один раз вводим свою админскую учётку

```
# Получаем путь к папке скрипта
$scriptPath = $PSScriptRoot

# Читаем список компьютеров из POS.txt
$computers = Get-Content "$scriptPath\POS.txt"

# Добавляем домен, если его нет (для sobeautiful.ru)
$domain = ".sobeautiful.ru"
$computers = $computers | ForEach-Object {
    if ($_ -notmatch $domain) { $_ + $domain } else { $_ }
}

# Просим учётные данные администратора (один раз)
$credential = Get-Credential -Message "Введите учётные данные администратора домена (например, sobeautiful\admin)"

# Подготавливаем лог-файл
$logFile = "$scriptPath\log.txt"
"Запуск скрипта: $(Get-Date)" | Out-File $logFile

# Цикл по каждому компьютеру
foreach ($computer in $computers) {
    try {
        # Выполняем команду на удалённом ПК
        Invoke-Command -ComputerName $computer -Credential $credential -ScriptBlock {
            sc.exe start regime
        } -ErrorAction Stop
        
        # Логируем успех
        "Успех: Команда выполнена на $computer" | Out-File $logFile -Append
        Write-Host "Успех на $computer" -ForegroundColor Green
    }
    catch {
        # Логируем ошибку
        "Ошибка на $computer`: $($_.Exception.Message)" | Out-File $logFile -Append -Encoding UTF8
		Write-Host "Ошибка на $computer`: $($_.Exception.Message)" -ForegroundColor Red
    }
}

"Скрипт завершён: $(Get-Date)" | Out-File $logFile -Append
Write-Host "Лог сохранён в $logFile"
```
