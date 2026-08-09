# Laravel Kurdish Error Pages

A Kurdish localization  for **Laravel error pages and HTTP error messages**.

This project provides Laravel error pages in **Kurdish**, making applications more accessible to Kurdish-speaking users.

## 🌍 Supported Dialects

This project includes:
 
* 🟢 Kurdish Sorani (کوردیی ناوەندی)
* 🔵 Kurdish Kurmanji (Kurmancî)

## 🚨 Supported HTTP Errors

The project includes Kurdish translations for common HTTP errors, including:

| Status | HTTP Error            |
| -----: | --------------------- |
|    400 | Bad Request           |
|    401 | Unauthorized          |
|    402 | Payment Required      |
|    403 | Forbidden             |
|    404 | Not Found             |
|    405 | Method Not Allowed    |
|    406 | Not Acceptable        |
|    408 | Request Timeout       |
|    409 | Conflict              |
|    410 | Gone                  |
|    419 | Page Expired          |
|    422 | Unprocessable Entity  |
|    423 | Locked                |
|    429 | Too Many Requests     |
|    500 | Internal Server Error |
|    501 | Not Implemented       |
|    502 | Bad Gateway           |
|    503 | Service Unavailable   |
|    504 | Gateway Timeout       |

## 📁 Structure

The Laravel error pages are located in:

```text
resources/
└── views/
    └── errors/
        ├── 400.blade.php
        ├── 401.blade.php
        ├── 402.blade.php
        ├── 403.blade.php
        ├── 404.blade.php
        ├── 405.blade.php
        ├── 406.blade.php
        ├── 408.blade.php
        ├── 409.blade.php
        ├── 410.blade.php
        ├── 419.blade.php
        ├── 422.blade.php
        ├── 423.blade.php
        ├── 429.blade.php
        ├── 500.blade.php
        ├── 501.blade.php
        ├── 502.blade.php
        ├── 503.blade.php
        └── 504.blade.php
```

## ⚙️ Installation

Select your dialect then Copy the `errors` directory into your Laravel application's:

```text
resources/views/
```

Your application should then have:

```text
resources/views/errors/
```

Laravel automatically looks for error views in this directory.

## 🌐کوردی Kurdî 

 

پاکێجێکی خۆجێییکردنی کوردی بۆ **لاپەڕەکانی هەڵەی لاراڤێل و پەیامی هەڵەی HTTP**.  
ئەم پڕۆژەیە لاپەڕەی هەڵەی لاراڤێل بە زمانی **کوردی** دابین دەکات، ئەمەش وا دەکات بەرنامەکان زیاتر دەستیان پێ بگات بۆ بەکارهێنەرانی کورد زمان.

 
Pakêtek herêmîkirina Kurdî ji bo **rûpelên xeletiyên  Laravel û peyamên xeletiyên  HTTP**.

Ev proje rûpelên xeletiyên  Laravel bi **kurdî** peyda dike, û serîlêdanan ji bo bikarhênerên ku bi kurdî diaxivin hêsantir dike.

  

## 🌍 زاراوە پشتگیری کراوەکان Zaravayên Piştgirîkirî

ئەم پڕۆژەیە بریتییە لە (  Ev proje ev tiştan dihewîne )
 
* 🟢 کوردی سۆرانی ( Kurdiya Soranî )
* 🔵 کوردی کرمانجی   ( Kurdiya Kurmancî)



  
## 🚨 هەڵەی HTTP پشتگیری دەکرێت     ( Xeletiyên HTTP yên piştgirîkirî )
  
لیستی هەڵە پشتگیریکراوەکان لە خشتەی سەرەوەدا باسکراوە  
navnîşa xeletiyên piştgirîkirî di tabloya jorîn de hatî destnîşan kirin


     

## ⚙️ دامەزراندنی sazkirin

زاراوەی خۆت هەڵبژێرە پاشان فۆڵدەری `errors` کۆپی بکە بۆ ناو بەرنامەی Laravel ـەکەت:(
Zaravaya xwe hilbijêre û dû re peldanka `errors` kopî bike nav app xwe yê Laravel
)


```text
resources/views/
```


پاشان ئەپەکەت دەبێت ئەمانەی هەبێت:(   Divê app te wiha be  )


```text
resources/views/errors/
```


