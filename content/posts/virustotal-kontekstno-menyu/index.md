+++
title = "VirusTotal в контекстното меню на Windows 11 – само с вградени инструменти"
slug = "virustotal-kontekstno-menyu"
date = "2026-12-14T19:15:00.000+02:00"
author = "mos"
draft = false
description = "Как да добавите в контекстното меню на File Explorer проверка на файл във VirusTotal по hash и качване за анализ – само с PowerShell, curl.exe и регистъра на Windows 11, без допълнителни програми."
tags = ["VirusTotal", "Windows 11", "Контекстно меню", "PowerShell", "curl", "Регистър", "Сигурност"]
coverImg = "main.png"
+++
Изтеглили сте файл и искате да проверите дали е безопасен. Отваряте VirusTotal, натискате **Choose file**, търсите файла в папките… и така всеки път. А какво ще кажете за **десен бутон → VirusTotal**?

Самият VirusTotal предлага такава програма, но можем да се справим и без нищо допълнително – само с инструментите, които вече са в Windows 11: **PowerShell**, **curl.exe** и **регистъра**.

### Как ще работи?

Ще добавим два записа в контекстното меню:

- **VirusTotal - check hash** – изчислява SHA-256 отпечатъка (hash) на файла и отваря страницата му във VirusTotal. **Файлът не напуска компютъра.** Ако някой вече е проверявал същия файл, веднага виждате резултата от десетки антивирусни програми.
- **VirusTotal - upload** – качва файла за анализ и отваря резултата. Нужен е безплатен **API ключ**.

[![](virustotal-01-shema.png "{{< icon "link" >}}*фиг. 1*")](virustotal-01-shema.png)

Проверката по hash е достатъчна в повечето случаи – популярните програми и известните вируси почти винаги вече са в базата. Качването е за нови или редки файлове, за които VirusTotal казва, че не ги познава.

{{< callout >}}
**Качените файлове не са лични.** Всичко, което качите във VirusTotal, става достъпно за абонатите на услугата – компании за сигурност и изследователи. **Никога не качвайте** лични документи, договори, снимки или файлове с пароли. За тях използвайте само проверката по hash.
{{< /callout >}}

### Стъпка 1: Скриптът

Създайте папка `C:\Tools`, отворете Notepad, поставете следния текст и го запишете като `C:\Tools\vt.ps1`:

```powershell
param([string]$Path, [switch]$Upload)

$hash = (Get-FileHash -LiteralPath $Path -Algorithm SHA256).Hash

if ($Upload) {
    if (-not $env:VT_API_KEY) {
        # Няма API ключ – отваряме страницата за ръчно качване
        Start-Process 'https://www.virustotal.com/gui/home/upload'
        return
    }
    curl.exe -s -H "x-apikey: $env:VT_API_KEY" -F "file=@$Path" `
        https://www.virustotal.com/api/v3/files | Out-Null
}

Start-Process "https://www.virustotal.com/gui/file/$hash"
```

Какво прави:

- `Get-FileHash` изчислява SHA-256 отпечатъка на файла.
- При качване `curl.exe` – вграден в Windows 11 – изпраща файла към VirusTotal с вашия API ключ.
- `Start-Process` отваря страницата на файла в браузъра по подразбиране.

### Стъпка 2: API ключ (само за качване)

Ако ви трябва само проверката по hash, прескочете тази стъпка.

1. Влезте в [virustotal.com](https://www.virustotal.com). Не е нужно да създавате нов акаунт – на страницата за вход можете да използвате профила си в **Google**, **Microsoft** или **GitHub**. VirusTotal е собственост на Google, но работи и с другите два. Ако предпочитате отделен акаунт, регистрирайте се с имейл.
2. Отворете менюто с профила си горе вдясно и изберете **API key**.
3. Копирайте ключа.
4. Отворете PowerShell (не е нужно като администратор) и запишете ключа като променлива на средата:

```powershell
[Environment]::SetEnvironmentVariable('VT_API_KEY', 'поставете-ключа-тук', 'User')
```

Така ключът не е записан в самия скрипт и няма да го споделите неволно, ако изпратите скрипта на някого. Променливата важи за новоотворените програми – рестартирайте File Explorer или излезте и влезте отново в Windows.

Безплатният ключ е **само за лична, некомерсиална употреба** и има ограничения: около **4 заявки в минута** и **500 на ден**. По този начин се качват файлове **до 32 MB**.

### Стъпка 3: Записите в контекстното меню

Отворете Notepad, поставете текста и го запишете като `vt.reg`:

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Classes\*\shell\VirusTotalHash]
@="VirusTotal - check hash"

[HKEY_CURRENT_USER\Software\Classes\*\shell\VirusTotalHash\command]
@="powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File \"C:\\Tools\\vt.ps1\" -Path \"%1\""

[HKEY_CURRENT_USER\Software\Classes\*\shell\VirusTotalUpload]
@="VirusTotal - upload"

[HKEY_CURRENT_USER\Software\Classes\*\shell\VirusTotalUpload\command]
@="powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File \"C:\\Tools\\vt.ps1\" -Path \"%1\" -Upload"
```

Щракнете два пъти върху `vt.reg` и потвърдете. Записите са в `HKEY_CURRENT_USER`, затова **не са нужни администраторски права** и менюто се появява само за вашия потребител.

Звездичката `*` в пътя означава „за всички файлове“. `%1` е пътят до файла, върху който сте щракнали. `-ExecutionPolicy Bypass` позволява на точно този скрипт да се изпълни, без да променяте общата политика на PowerShell.

### Как се използва?

Щракнете с десния бутон върху файл. В Windows 11 записите **не са в краткото меню** – изберете **Show more options** или направо натиснете **Shift + десен бутон**, за да видите класическото меню.

[![](virustotal-02-menu.png "{{< icon "link" >}}*фиг. 2*")](virustotal-02-menu.png)

- **VirusTotal - check hash** – след миг браузърът показва резултата. Ако пише, че файлът не е намерен, значи никой не го е проверявал досега.
- **VirusTotal - upload** – файлът се качва и се отваря страницата му. Анализът на нов файл отнема около минута – ако страницата е празна, презаредете я.

Новото кратко меню в Windows 11 приема допълнителни записи само от програми, инсталирани като подписан пакет. С вградените инструменти това не е възможно, затова използваме класическото меню.

### Как да премахнете записите?

Запишете този текст като `vt-remove.reg` и го стартирайте. Минусът пред ключа означава „изтрий“:

```reg
Windows Registry Editor Version 5.00

[-HKEY_CURRENT_USER\Software\Classes\*\shell\VirusTotalHash]

[-HKEY_CURRENT_USER\Software\Classes\*\shell\VirusTotalUpload]
```

След това изтрийте `C:\Tools\vt.ps1`, а ако сте записали API ключ:

```powershell
[Environment]::SetEnvironmentVariable('VT_API_KEY', $null, 'User')
```

{{< callout >}}
**„Чисто“ във VirusTotal не означава „безопасно“.** Нов вирус може още да не се разпознава от нито една антивирусна програма. Ако файлът е от непознат източник, изпробвайте го първо в [Windows Sandbox](https://cursor.bg/posts/windows-sandbox/).
{{< /callout >}}

### Заключение

С един скрипт и един `.reg` файл проверката във VirusTotal става на две щраквания. Проверката по hash е мигновена и не изпраща нищо, а качването ви дава мнението на десетки антивирусни програми за нови файлове. Добър ред за непознати файлове е: **VirusTotal → Windows Sandbox → вашият компютър**.
