<p align="center">
  <img src="logo.png" alt="STORM TASK MANAGER" width="128" height="128"/>
</p>

<h1 align="center">STORM TASK MANAGER</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Svelte-SvelteKit-f97316?style=for-the-badge&logo=svelte&logoColor=white" alt="Svelte SvelteKit"/>
  <img src="https://img.shields.io/badge/Runtime-Node.js-10b981?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Runtime Node.js"/>
  <img src="https://img.shields.io/badge/Bundler-Vite-8b5cf6?style=for-the-badge&logo=vite&logoColor=white" alt="Bundler Vite"/>
  <img src="https://img.shields.io/badge/Database-MS_SQL-3b82f6?style=for-the-badge" alt="Database MS SQL"/>
  <img src="https://img.shields.io/badge/Platform-Windows_10_%2F_11-06b6d4?style=for-the-badge" alt="Platform Windows 10 / 11"/>
  <img src="https://img.shields.io/badge/Ecosystem-STORM_SOFT-ec4899?style=for-the-badge" alt="Ecosystem STORM SOFT"/>
</p>

## Описание

**STORM TASK MANAGER** - высокоинформативный диспетчер задач и веб-платформа управления процессами и рабочими заданиями экосистемы STORM SOFT. Решение объединяет клиентский интерфейс на базе Svelte, SvelteKit и GSAP с серверной частью на Node.js, хранилищем Microsoft SQL Server, авторизацией по JWT и bcryptjs, планировщиком node-cron и интеграцией Google API, а также сохраняет инструменты детального контроля процессов, потоков, дескрипторов (Handles), загруженных DLL-модулей, сетевых соединений и энергопотребления в Windows.

## Происхождение и форки

Оригинальная разработка в составе экосистемы **STORM SOFT**, объединяющая локальную веб-платформу управления задачами и инструменты системного мониторинга Windows.

## Описание технологического стека

- **Фронтенд и анимации**: Svelte, SvelteKit, Vite, HTML5, CSS, GSAP (а также профили TypeScript, React, Tailwind CSS и Electron для настольной редакции).
- **Серверная часть и база данных**: Node.js (`@sveltejs/adapter-node`), Microsoft SQL Server (`mssql`), планировщик `node-cron`, конфигурация `dotenv`.
- **Безопасность и API**: авторизация `jsonwebtoken` (JWT), хэширование паролей `bcryptjs`, управление `cookie` и интеграция `googleapis`.
- **Системные API и автоматизация Windows**: Windows Toolhelp32, NtQuerySystemInformation, Performance Counters, C++ / C# (.NET), а также скрипты `keep_alive.bat` и `start_hidden.vbs`.

## Ключевые возможности

- **Управление задачами и веб-интерфейс**: реактивный многостраничный интерфейс на SvelteKit с плавными анимациями GSAP и адаптивной версткой.
- **Хранение данных и безопасность**: работа с базой данных Microsoft SQL Server через mssql, хэширование паролей bcryptjs, сессии на cookie и токены доступа jsonwebtoken (JWT).
- **Автоматизация и внешние интеграции**: планирование регулярных фоновых операций через node-cron и обмен данными с сервисами Google через googleapis.
- **Детальный анализ процессов Windows**: просмотр дерева процессов, командной строки запуска, переменных окружения и загруженных DLL-модулей.
- **Мониторинг дескрипторов и сети**: отслеживание открытых дескрипторов (Handles), блокирующих файлы, и активных TCP/UDP соединений с указанием удаленных IP-адресов и портов.
- **Автономный и скрытый запуск в Windows**: поддержка скриптов keep_alive.bat и start_hidden.vbs для фонового поддержания работы сервиса.

## Поддерживаемые платформы и форматы

- **Настольные ОС**: Windows 10, Windows 11 (x64) для клиентских сборок и системного мониторинга.
- **Серверное окружение и браузеры**: Node.js (адаптер SvelteKit для Node) и современные веб-браузеры с поддержкой HTML5 и CSS.

## Установка и запуск

- **Готовая сборка для Windows**: скачайте Setup.exe или Portable.zip из раздела Releases, распакуйте или установите приложение и при необходимости запустите его от имени Администратора для полного доступа к системным процессам.
- **Запуск из исходного кода**: установите зависимости командой `npm install`, настройте переменные окружения `.env` (подключение MS SQL, секреты JWT и ключи Google API) и выполните `npm run dev` или `npm run build` с последующим `npm run preview`.
- **Фоновый сервис и автоподдержание**: используйте `start_hidden.vbs` и `keep_alive.bat` для тихого запуска и автоматического контроля доступности локального узла в Windows.

## Благодарности

- **Программы и утилиты**: Mark Russinovich (Sysinternals) - за архитектурные идеи Process Explorer; wj32 и команда Process Hacker / System Informer - за открытые наработки в области системного инспектирования Windows.
- **Технологии и библиотеки**: Svelte, SvelteKit, Vite, GSAP, Node.js, mssql, googleapis, jsonwebtoken, bcryptjs, node-cron, cookie и dotenv.
- **Системные API и сервисы**: Windows Toolhelp32, NtQuerySystemInformation, Performance Counters и облачные интерфейсы Google API.
- **Дизайн-система и экосистема**: экосистема приложений STORM SOFT и общие стандарты интерфейса STORM.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Leistungsstarker Aufgaben- und Prozessmanager aus dem STORM SOFT Oekosystem auf Basis von SvelteKit, Node.js, MS SQL und Windows-Systeminspektion.**

- **Reaktive Aufgabenoberflaeche**: Moderne Web-UI auf Basis von SvelteKit, Vite und fluessigen GSAP-Animationen.
- **Datenbank und Sicherheit**: Anbindung an Microsoft SQL Server (mssql), JWT-Authentifizierung, Cookies und bcryptjs-Hashing.
- **Automatisierung und Integration**: Zeitgesteuerte Hintergrundjobs mit node-cron sowie Anbindung an Google APIs.
- **Detaillierte Windows-Prozessanalyse**: Einsicht in Prozessbaeume, geoeffnete Handles, geladene DLL-Module und aktive TCP/UDP-Verbindungen.
- **Ausfallsicherer Hintergrundbetrieb**: Unterstuetzung fuer stillen Start und Dauerbetrieb ueber start_hidden.vbs und keep_alive.bat.

Laden Sie Setup.exe oder Portable.zip fuer Windows herunter oder starten Sie den Quellcode mit npm install und npm run build.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**Feature-rich task manager and Windows process monitor in the STORM SOFT ecosystem powered by SvelteKit, Node.js, MS SQL, and deep system inspection.**

- **Reactive Task Workspace**: Multi-view web interface built with Svelte, SvelteKit, Vite, and smooth GSAP animations.
- **Database and Auth Stack**: Microsoft SQL Server persistence via mssql, JWT authentication, cookies, and bcryptjs password hashing.
- **Scheduling and Cloud Sync**: Automated background tasks powered by node-cron and Google API integration via googleapis.
- **Deep Windows Process Inspection**: Inspect process trees, command lines, open file handles, loaded DLL modules, and TCP/UDP connections.
- **Background Resilience Scripts**: Includes start_hidden.vbs and keep_alive.bat for silent launch and continuous service uptime on Windows.

Download Setup.exe or Portable.zip for Windows, or run from source using npm install and npm run build.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Gestor de tareas y monitor de procesos de STORM SOFT basado en SvelteKit, Node.js, MS SQL y herramientas avanzadas de control para Windows.**

- **Interfaz reactiva de tareas**: Aplicacion web construida con SvelteKit, Vite y animaciones fluidas con GSAP.
- **Base de datos y seguridad**: Persistencia en Microsoft SQL Server (mssql), autenticacion JWT, cookies y cifrado bcryptjs.
- **Automatizacion e integracion**: Tareas programadas con node-cron y conexion directa con Google APIs.
- **Inspeccion de procesos de Windows**: Analisis del arbol de procesos, identificadores (Handles), modulos DLL y conexiones TCP/UDP.
- **Ejecucion continua en segundo plano**: Scripts start_hidden.vbs y keep_alive.bat para inicio silencioso y disponibilidad constante.

Descarga Setup.exe o Portable.zip para Windows, o ejecuta desde el codigo fuente con npm install y npm run build.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Gestionnaire de taches et moniteur de processus STORM SOFT combinant SvelteKit, Node.js, MS SQL et l'inspection systeme sous Windows.**

- **Interface reactive des taches**: Application web SvelteKit et Vite enrichie par des animations fluides GSAP.
- **Base de donnees et securite**: Stockage Microsoft SQL Server (mssql), authentification JWT, cookies et hachage bcryptjs.
- **Planification et API cloud**: Taches automatisees avec node-cron et integration des services Google API.
- **Analyse detaillee sous Windows**: Inspection de l'arbre des processus, des Handles ouverts, des DLL et du trafic TCP/UDP.
- **Execution silencieuse et continue**: Scripts start_hidden.vbs et keep_alive.bat pour le lancement discret et le maintien du service.

Telechargez Setup.exe ou Portable.zip pour Windows, ou lancez les sources via npm install puis npm run build.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Gestore attivita e monitor di processi dell'ecosistema STORM SOFT basato su SvelteKit, Node.js, MS SQL e strumenti di controllo per Windows.**

- **Interfaccia reattiva per le attivita**: Applicazione web realizzata con SvelteKit, Vite e animazioni fluide GSAP.
- **Database e sicurezza**: Integrazione con Microsoft SQL Server (mssql), token JWT, cookie e hashing bcryptjs.
- **Automazione e servizi cloud**: Pianificazione periodica con node-cron e collegamento alle Google API.
- **Analisi dei processi Windows**: Ispezione dell'albero dei processi, Handle aperti, moduli DLL e connessioni TCP/UDP.
- **Esecuzione continua in background**: Script start_hidden.vbs e keep_alive.bat per avvio nascosto e continuita operativa.

Scarica Setup.exe o Portable.zip per Windows, oppure avvia dai sorgenti con npm install e npm run build.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Gerenciador de tarefas e monitor de processos do ecossistema STORM SOFT desenvolvido com SvelteKit, Node.js, MS SQL e diagnostico para Windows.**

- **Interface reativa de tarefas**: Aplicacao web construida com SvelteKit, Vite e animacoes fluidas via GSAP.
- **Banco de dados e seguranca**: Persistencia em Microsoft SQL Server (mssql), autenticacao JWT, cookies e hash bcryptjs.
- **Agendamento e integracao**: Rotinas automaticas com node-cron e integracao direta com Google APIs.
- **Inspecao de processos Windows**: Visualizacao da arvore de processos, Handles abertos, modulos DLL e conexoes TCP/UDP.
- **Execucao silenciosa continua**: Scripts start_hidden.vbs e keep_alive.bat para inicializacao discreta e disponibilidade constante.

Baixe Setup.exe ou Portable.zip para Windows, ou execute pelo codigo-fonte com npm install e npm run build.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Trinh quan ly tac vu va giam sat tien trinh thuoc he sinh thai STORM SOFT dua tren SvelteKit, Node.js, MS SQL va cong cu kiem tra he thong Windows.**

- **Giao dien tac vu phan hoi nhanh**: Ung dung web xay dung tren SvelteKit, Vite va hieu ung GSAP muot ma.
- **Co so du lieu va bao mat**: Ket noi Microsoft SQL Server (mssql), xac thuc JWT, cookie va bam mat khau bcryptjs.
- **Tu dong hoa va dong bo dam may**: Lap lich tac vu dinh ky bang node-cron va tich hop Google API.
- **Phan tich tien trinh Windows chuyen sau**: Kiem tra cay tien trinh, Handle dang mo, module DLL va ket noi mang TCP/UDP.
- **Van hanh nen on dinh**: Ho tro script start_hidden.vbs va keep_alive.bat de khoi chay an va duy tri dich vu.

Tai xuong Setup.exe hoac Portable.zip cho Windows, hoac chay tu ma nguon bang npm install va npm run build.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Высокаінфарматыўны дыспетчар задач і манітор працэсаў экасістэмы STORM SOFT на базе SvelteKit, Node.js, MS SQL і сістэмных інтэрфейсаў Windows.**

- **Вэб-інтэрфейс кіравання задачамі**: рэактыўная праграма на SvelteKit з плыўнымі анімацыямі GSAP.
- **База даных і бяспека**: інтэграцыя з Microsoft SQL Server, JWT-аўтарызацыя, cookie-сесіі і хэшаванне bcryptjs.
- **Аўтаматызацыя і вонкавыя сэрвісы**: планаванне фонавых заданняў праз node-cron і сувязь з Google API.
- **Кантроль працэсаў Windows**: аналіз дрэва працэсаў, адкрытых дэскрыптараў (Handles), DLL-модуляў і сеткавых злучэнняў TCP/UDP.
- **Фонавая праца сэрвісу**: скрыпты start_hidden.vbs і keep_alive.bat для ціхага запуску і падтрымання працы вузла.

Спампуйце Setup.exe або Portable.zip для Windows, або запусціце з зыходнага кода праз npm install і npm run build.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Диспетчер задач и монитор процессов экосистемы STORM SOFT на базе SvelteKit, Node.js, MS SQL и системных средств инспектирования Windows.**

- **Реактивный интерфейс задач**: веб-приложение на SvelteKit и Vite с плавными анимациями GSAP.
- **База данных и авторизация**: подключение Microsoft SQL Server через mssql, JWT-токены, cookie и хэширование bcryptjs.
- **Планировщик и облачные API**: фоновые задания через node-cron и интеграция с сервисами Google API.
- **Глубокий контроль процессов Windows**: дерево процессов, открытые дескрипторы (Handles), DLL-модули и активные TCP/UDP соединения.
- **Стабильная фоновая работа**: скрипты start_hidden.vbs и keep_alive.bat для тихого запуска и поддержания сервиса.

Скачайте Setup.exe или Portable.zip для Windows либо запустите проект из исходников через npm install и npm run build.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Інформативний диспетчер завдань і монітор процесів екосистеми STORM SOFT на базі SvelteKit, Node.js, MS SQL та системного контролю Windows.**

- **Реактивний інтерфейс завдань**: вебзастосунок на SvelteKit і Vite з плавними анімаціями GSAP.
- **База даних та безпека**: інтеграція з Microsoft SQL Server (mssql), авторизація JWT, cookie та хешування bcryptjs.
- **Автоматизація та хмарні API**: планування фонових операцій через node-cron і взаємодія з Google API.
- **Детальний аналіз процесів Windows**: дерево процесів, відкриті дескриптори (Handles), завантажені DLL-модулі та мережеві з'єднання TCP/UDP.
- **Фонова стійкість сервісу**: скрипти start_hidden.vbs і keep_alive.bat для тихого запуску та безперебійної роботи.

Завантажте Setup.exe або Portable.zip для Windows або запустіть із вихідного коду через npm install та npm run build.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**STORM SOFT ایکوسسٹم کا جامع ٹاسک منیجر اور ونڈوز پراسیس مانیٹر جو SvelteKit، Node.js اور MS SQL پر تیار کیا گیا ہے۔**

- **ری ایکٹو ٹاسک انٹرفیس**: SvelteKit، Vite اور ہموار GSAP اینیمیشنز پر مبنی جدید ویب ماحول۔
- **ڈیٹا بیس اور سیکیورٹی**: Microsoft SQL Server (mssql) کنکشن، JWT توثیق، کوکیز اور bcryptjs انکرپشن۔
- **شیڈولنگ اور کلاؤڈ ربط**: node-cron کے ذریعے خودکار ٹاسکس اور Google API کے ساتھ انضمام۔
- **ونڈوز پراسیس معائنہ**: پراسیس ٹری، کھلے ہینڈلز، DLL ماڈیولز اور فعال TCP/UDP کنکشنز کی نگرانی۔
- **مسلسل پس منظر سروس**: ونڈوز پر خاموش آغاز اور سروس برقرار رکھنے کے لیے start_hidden.vbs اور keep_alive.bat۔

ونڈوز کے لیے Setup.exe یا Portable.zip ڈاؤن لوڈ کریں، یا سورس کوڈ سے npm install اور npm run build چلائیں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**مدير مهام ومراقب عمليات متكامل من منظومة STORM SOFT يجمع بين واجهة SvelteKit السريعة وخادم Node.js وقاعدة بيانات MS SQL وأدوات فحص نظام Windows.**

- **إدارة المهام عبر الويب**: واجهة تفاعلية مبنية على SvelteKit مع رسوم متحركة سلسة عبر GSAP.
- **أمان البيانات والمصادقة**: التكامل مع Microsoft SQL Server ومصادقة JWT وتشفير كلمات المرور عبر bcryptjs.
- **الجدولة والتكامل السحابي**: أتمتة المهام الدورية بواسطة node-cron والربط مع خدمات Google API.
- **مراقبة عمليات Windows**: فحص شجرة العمليات والمقابض المفتوحة والوحدات المحملة واتصالات TCP/UDP.
- **تشغيل خلفي مستقر**: دعم التشغيل الصامت وإعادة التشغيل التلقائي عبر start_hidden.vbs و keep_alive.bat.

قم بتثبيت Setup.exe أو فك ضغط Portable.zip على نظام Windows، أو شغّل المشروع من المصدر عبر npm install ثم npm run build.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**STORM SOFT इकोसिस्टम का सशक्त टास्क मैनेजर और Windows प्रोसेस मॉनिटर, जो SvelteKit, Node.js और MS SQL पर आधारित है।**

- **रिएक्टिव टास्क इंटरफेस**: SvelteKit, Vite और स्मूथ GSAP एनिमेशन पर आधारित आधुनिक वेब कार्यक्षेत्र।
- **डेटाबेस और सुरक्षा**: Microsoft SQL Server (mssql) स्टोरेज, JWT प्रमाणीकरण, कुकी सत्र और bcryptjs हैशिंग।
- **ऑटोमेशन और क्लाउड सिंक**: node-cron के माध्यम से शेड्यूल किए गए कार्य और Google API का एकीकरण।
- **Windows प्रोसेस निरीक्षण**: प्रोसेस ट्री, खुले हैंडल, लोड किए गए DLL मॉड्यूल और सक्रिय TCP/UDP कनेक्शन की जांच।
- **निरंतर बैकग्राउंड संचालन**: Windows पर साइलेंट लॉन्च और अपटाइम बनाए रखने के लिए start_hidden.vbs और keep_alive.bat।

Windows के लिए Setup.exe या Portable.zip डाउनलोड करें, या सोर्स से npm install और npm run build चलाएं।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**STORM SOFT ইকোসিস্টেমের জন্য SvelteKit, Node.js ও MS SQL-ভিত্তিক আধুনিক টাস্ক ম্যানেজার এবং Windows প্রসেস মনিটর।**

- **রিঅ্যাক্টিভ টাস্ক ইন্টারফেস**: SvelteKit ও Vite-ভিত্তিক ওয়েব ইন্টারফেস এবং GSAP অ্যানিমেশন।
- **ডেটাবেজ ও নিরাপত্তা**: Microsoft SQL Server (mssql) সংযোগ, JWT টোকেন, কুকি এবং bcryptjs এনক্রিপশন।
- **অটোমেশন ও ক্লাউড সংযোগ**: node-cron দিয়ে সময়সূচি পরিচালনা এবং Google API ইন্টিগ্রেশন।
- **Windows প্রসেস বিশ্লেষণ**: প্রসেস ট্রি, ওপেন হ্যান্ডেল, DLL মডিউল এবং সক্রিয় TCP/UDP নেটওয়ার্ক সংযোগ পর্যবেক্ষণ।
- **নিরবচ্ছিন্ন ব্যাকগ্রাউন্ড সেবা**: Windows-এ নীরব চালু ও সচল রাখার জন্য start_hidden.vbs ও keep_alive.bat স্ক্রিপ্ট।

Windows-এ Setup.exe বা Portable.zip ব্যবহার করুন, অথবা সোর্স কোড থেকে npm install ও npm run build চালিয়ে শুরু করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**SvelteKit・Node.js・MS SQLとWindowsシステム監視機能を統合したSTORM SOFTエコシステムのタスクマネージャー。**

- **リアクティブなタスク管理UI**: SvelteKit、Vite、GSAPアニメーションを組み合わせた高速なWebインターフェース。
- **データベースと認証基盤**: Microsoft SQL Server (mssql)、JWT認証、Cookie管理、bcryptjsによる安全なハッシュ化。
- **自動スケジュールとクラウド連携**: node-cronによる定期実行およびgoogleapisを介したGoogle API連携。
- **Windowsプロセス詳細解析**: プロセスツリー、オープン中のハンドル、DLLモジュール、TCP/UDP通信を詳細に監視。
- **バックグラウンド常駐スクリプト**: start_hidden.vbsとkeep_alive.batによるWindowsでのサイレント起動と稼働維持。

Windows向けにSetup.exeまたはPortable.zipを入手するか、ソースからnpm installとnpm run buildで起動してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**融合 SvelteKit、Node.js、MS SQL 与 Windows 系统进程监控能力的 STORM SOFT 生态任务管理器。**

- **响应式任务界面**: 基于 SvelteKit、Vite 与 GSAP 流畅动画构建的现代化 Web 工作区。
- **数据库与安全认证**: 集成 Microsoft SQL Server (mssql)、JWT 身份验证、Cookie 会话与 bcryptjs 密码哈希。
- **定时调度与云端集成**: 通过 node-cron 执行周期性后台任务，并接入 Google API 服务。
- **Windows 进程深度监控**: 查看进程树、打开的句柄 (Handles)、已加载的 DLL 模块以及实时 TCP/UDP 网络连接。
- **后台静默与保活机制**: 提供 start_hidden.vbs 与 keep_alive.bat 脚本，支持在 Windows 环境下静默启动与持续运行。

下载适用于 Windows 的 Setup.exe 或 Portable.zip，或从源码执行 npm install 与 npm run build 启动。

</div>

</details>
