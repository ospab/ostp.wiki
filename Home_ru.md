# OSTP — Ospab Stealth Transport Protocol

![GitHub Release](https://img.shields.io/github/v/release/ospab/ostp?style=flat-square&color=blue)
![License: BSL 1.1](https://img.shields.io/badge/License-BSL%201.1-orange.svg?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android-green.svg?style=flat-square)
![Build](https://img.shields.io/github/actions/workflow/status/ospab/ostp/release.yml?style=flat-square&label=CI%2FCD)
![Crypto](https://img.shields.io/badge/Crypto-Noise__NNpsk0-blueviolet?style=flat-square)
![Transport](https://img.shields.io/badge/Transport-UDP-informational?style=flat-square)

Добро пожаловать в Wiki проекта OSTP. | [English version / Английская версия](Home)

## Навигация

| Страница | Описание |
|---|---|
| [Установка](Installation_ru) | Развёртывание сервера и клиента |
| [Конфигурация](Configuration_ru) | Полный справочник config.json |
| [Протокол](Protocol-Design_ru) | Wire-формат, криптография, защита от DPI |
| [GUI-клиент](GUI-Client_ru) | Приложение для Windows |
| [Ссылки-приглашения](Share-Links_ru) | Формат `ostp://` URI |
| [Сборка](Building-from-Source_ru) | Компиляция из исходников |
| [FAQ](FAQ_ru) | Часто задаваемые вопросы |

## Что такое OSTP?

**Ospab Stealth Transport Protocol** — UDP-протокол зашифрованного туннелирования, разработанный для максимальной устойчивости к DPI и ТСПУ. Каждый байт на проводе криптографически неотличим от случайного шума.

### Ключевые особенности

| Возможность | Описание |
|---|---|
| **Полная обфускация** | Принцип Керкгоффса — безопасность зависит только от ключа |
| **Noise_NNpsk0** | X25519 + ChaChaPoly + BLAKE2s — Forward Secrecy |
| **Надёжный UDP (ARQ)** | Selective ACK, ретрансмиссия, буфер переупорядочивания |
| **Мультиплексирование** | Множество TCP-потоков в одной UDP-сессии |
| **Кросс-платформа** | Windows, Linux, macOS, Android, FreeBSD, MIPS, RISC-V |
| **TUN-режим** | Полный VPN через виртуальный сетевой адаптер |
| **Бесшовный роуминг** | Смена сети без разрыва сессии |

### Скачать

Последний релиз: [GitHub Releases](https://github.com/ospab/ostp/releases)
