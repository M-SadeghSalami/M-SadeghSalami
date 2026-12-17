<img src="assets/banner.jpg" alt="M. Sadegh Salami: توسعه‌دهنده‌ی Full-Stack و هوش مصنوعی" width="100%">

**توسعه‌دهنده‌ی Full-Stack و هوش مصنوعی.** این کارها را انجام می‌دهم:
- پلتفرم وب
- ایجنت و بات هوش مصنوعی
- سیستم پرسش‌وپاسخ روی اسناد (RAG)
- اتصال مدل‌های زبانی به CRM و پیام‌رسان‌ها

پروژه‌ای و دورکاری کار می‌کنم، با زمان و قیمت مشخص و تحویل مرحله‌ای.

*Full-stack & AI developer: web platforms, AI agents and bots, RAG over documents, and LLM integrations with CRMs and messengers via APIs, webhooks and n8n.*

## پروژه‌های منتخب

هر دو پروژه نسخه‌ی نمایشی آنلاین دارند که بدون نصب، در مرورگر امتحان می‌شود. هر دو تست خودکار، Docker و CI هم دارند.

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/M-SadeghSalami/ai-sales-agent"><img src="https://raw.githubusercontent.com/M-SadeghSalami/ai-sales-agent/main/docs/screenshots/playground.png" alt="ایجنت فروش: گفت‌وگو و ابزارهای صدازده‌شده"></a>

### [ایجنت فروش و پشتیبانی، با پنل CRM](https://github.com/M-SadeghSalami/ai-sales-agent)

ایجنتی که در وب‌سایت، تلگرام و بله به مشتری‌های فروشگاه جواب می‌دهد و برای این کار از ابزار استفاده می‌کند:
- محصول را جست‌وجو می‌کند.
- سفارش را با تأیید شماره‌ی موبایل پیگیری می‌کند.
- سرنخ فروش ثبت می‌کند.
- در صورت نیاز، گفت‌وگو را به همکار می‌سپارد.

همراه با:
- پنل React: گفت‌وگوها با جزئیات هر ابزار، جواب همکار، کانبان سرنخ‌ها
- مدل زبانی: Claude، هر مدل سازگار با OpenAI مثل Ollama، یا بدون مدل
- رویدادها با امضای HMAC برای n8n فرستاده می‌شوند. یک workflow آماده هم هست که در CI داخل n8n واقعی امتحان می‌شود.

**[نسخه‌ی نمایشی](https://m-sadeghsalami.github.io/ai-sales-agent/)** · [کد](https://github.com/M-SadeghSalami/ai-sales-agent)

`TypeScript` `React` `Fastify` `SQLite` `Claude API` `n8n` `Docker`

</td>
<td width="50%" valign="top">

<a href="https://github.com/M-SadeghSalami/persian-rag-assistant"><img src="https://raw.githubusercontent.com/M-SadeghSalami/persian-rag-assistant/main/docs/screenshot.png" alt="دستیار پرسش‌وپاسخ روی اسناد فارسی"></a>

### [دستیار پرسش‌وپاسخ روی اسناد فارسی (RAG)](https://github.com/M-SadeghSalami/persian-rag-assistant)

اسناد سازمان بارگذاری می‌شوند و جواب هر سؤال با ذکر منبع، از روی همان اسناد ساخته می‌شود. دستیار از طریق وب، تلگرام و بله، و API در دسترس است.

- نرمال‌سازی متن فارسی و جست‌وجوی BM25 با SQLite FTS5، به‌علاوه‌ی جست‌وجوی ترکیبی
- کیفیت جست‌وجو با ۲۷ سؤال برچسب‌خورده سنجیده شده است: hit@3 برابر 0.91 و MRR برابر 0.86
- نسخه‌ی 1.0.0 با ایمیج Docker روی GHCR منتشر شده است. پروژه CodeQL و Dependabot هم دارد.

**[نسخه‌ی نمایشی](https://m-sadeghsalami.github.io/persian-rag-assistant/)** · [کد](https://github.com/M-SadeghSalami/persian-rag-assistant)

`Python` `FastAPI` `SQLite FTS5` `Claude API` `Ollama` `Docker`

</td>
</tr>
</table>

## کارهایی که انجام می‌دهم، و نمونه‌اش

| کار | نمونه در همین صفحه |
|---|---|
| **پلتفرم تحت وب:** بک‌اند و فرانت‌اند | **[ایجنت فروش](https://github.com/M-SadeghSalami/ai-sales-agent):** API با Fastify و پنل CRM با React |
| **ایجنت و بات هوش مصنوعی** | **[ایجنت فروش](https://github.com/M-SadeghSalami/ai-sales-agent):** ایجنت با ابزار، تحویل گفت‌وگو به همکار، ربات تلگرام و بله |
| **پرسش‌وپاسخ روی اسناد (RAG)** | **[دستیار اسناد](https://github.com/M-SadeghSalami/persian-rag-assistant):** جواب با ارجاع به منبع، و ارزیابی کیفیت جست‌وجو با عدد |
| **اتصال به CRM و پیام‌رسان‌ها، اتوماسیون با n8n** | **هر دو پروژه:** API و webhook، و workflowهای آماده‌ی n8n که در CI اجرا و امتحان می‌شوند |
| **استقرار با Git، Docker و Linux** | **هر دو پروژه:** Docker و Compose، اجرای بدون root، CI در GitHub Actions. ایمیج آماده هم روی GHCR منتشر شده است. |

## ابزارها

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?logo=react&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI--compatible_APIs-412991?logo=openai&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?logo=telegram&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

## روش کار

- **ابزار و تست:** با ابزارهای هوش مصنوعی کد می‌نویسم و هر بخش را پیش از تحویل تست می‌کنم.
- **تحویل:** کار را مرحله‌به‌مرحله تحویل می‌دهم، با زمان و هزینه‌ی مشخص برای هر مرحله.
- **همراه هر پروژه این‌ها را تحویل می‌دهم:**
  - تست خودکار
  - راه‌اندازی با Docker
  - مستندات فارسی
  - فهرست صادقانه‌ی کارهایی که هنوز انجام نشده یا محدودیت دارند
