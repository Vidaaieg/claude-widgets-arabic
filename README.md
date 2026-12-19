# 📱 اعمل أي Widget في دماغك بـ Claude: الخطوات والـ Prompts بالمصري

<p align="center">
  <a href="#prompt"><img src="https://img.shields.io/badge/%E2%9A%A1%20GET%20THE%20PROMPT-COPY%20%26%20PASTE-F97316?style=for-the-badge" alt="خد الـ Prompt على طول" height="44"></a>
  <a href="#fill"><img src="https://img.shields.io/badge/%F0%9F%93%9D%20FILL%20YOUR%20DETAILS-NAME%20%C2%B7%20CITY%20%C2%B7%20STYLE-2563EB?style=for-the-badge" alt="املا بياناتك" height="44"></a>
</p>

<p align="center"><b>👆 دوس على الزرار البرتقاني وهتروح للـ Prompt على طول، املا الخانات والصقه في Claude.</b></p>

كل يوم الصبح بتفتح الـ Calendar، وبعده الـ Gmail، وبعده الـ Notes، عشان تعرف يومك فيه إيه؟
دلوقتي تطلب من Claude يعملك **widget** على شاشة موبايلك، يجمعلك كل ده، وتشوفه قبل ما تفتح أي برنامج.

هنا هتلاقي **الخطوات على iPhone وعلى Android، والـ Prompts جاهزة**، وكل واحد معاه شرح بيعمل إيه وامتى تستخدمه.

> 💡 انسخ الـ Prompt زي ما هو، وغيّر بس الحاجات اللي بين `[ ]`.

---

## ✅ قبل أي حاجة: هينفع معاك؟

| | iPhone / iPad | Android |
|---|---|---|
| **النظام** | iOS أو iPadOS 26.4 أو أحدث | Android 12 أو أحدث، و Android System WebView 140 أو أحدث |
| **البرنامج** | آخر نسخة من Claude | آخر نسخة من Claude |
| **الاشتراك** | Pro أو Max أو Ultra | Pro أو Max أو Ultra |

الميزة لسه **beta**، يعني ممكن حاجات تتغير. ولو ظهرلك إن الـ widget مش متاح للحساب بتاعك، يبقى الاشتراك مش فيه الميزة دي.

---

## 🔌 الأول: ركّب أول widget

**1. اطلبه:** افتح Claude على الموبايل، ابدأ شات عادي (مش incognito)، والصق أي Prompt من تحت. أو ابدأ من شكل جاهز من Settings ← Widgets.

**2. لو الـ widget محتاج Calendar أو Gmail أو Google Sheets:** وصّلهم بـ Claude من الـ Connectors الأول. التفاصيل على [Claude Help Center](https://support.claude.com).

**3. حطه على الشاشة:**

### 🍎 على iPhone
1. افتح برنامج Claude مرة واحدة بعد ما الـ widget يتعمل.
2. دوس مطوّل على شاشة الموبايل، وبعدين **Edit** ← **Add Widget**.
3. اختار **Claude**، وقلّب لحد **Widgets**، واختار المقاس.
4. دوس **Add Widget**، وبعدها **Choose**، واختار الـ widget بتاعك.

### 🤖 على Android
1. من الكارت اللي في الشات: دوس **Allow** لو طلبها، اختار المقاس، ودوس **Add to home screen**.
2. أو من الشاشة نفسها: دوس مطوّل ← **Widgets** ← **Claude** ← ضيف **Widget**، واختار بتاعك من اللستة.

**4. دوس Allow لو طلبها.** الـ widget اللي بيستخدم برنامج متوصل أو موقع بيستنى موافقتك مرة. اللي شغال بـ scheduled task مش بيسأل.

📖 الشرح الرسمي: [iPhone](https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios) · [Android](https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android)

---

<a id="fill"></a>

## 📝 املا بياناتك الأول (مرة واحدة بس)

كل الـ Prompts اللي تحت بتستخدم نفس الخانات دي. املا اللي محتاجه بس.

| الخانة | تكتب فيها إيه | مثال |
|---|---|---|
| `[YOUR NAME]` | اسمك | Steven |
| `[PHONE]` | نوع الموبايل | iPhone / Android |
| `[CITY]` | مدينتك | Cairo |
| `[TIME]` | عايز الملخص يجهز الساعة كام | 7:00 AM |
| `[LANGUAGE]` | لغة الكلام على الـ widget | Egyptian Arabic, right to left |
| `[STYLE]` | الشكل اللي في دماغك | white card, blue accent, big numbers |
| `[SHEET NAME]` | اسم الـ Google Sheet | December budget |
| `[BUDGET]` | ميزانية الشهر | 9,000 EGP |
| `[HABIT]` | العادة اللي عايز تلتزم بيها | reading 10 pages |
| `[TRIP]` | السفرية وتاريخها | Dahab, 5 January |
| `[WORK]` | شغلك أو البيزنس | online store |
| `[WIDGET NAME]` | اسم الـ widget (للـ Prompt رقم 9) | Morning brief |
| `[PROBLEM]` | المشكلة اللي عندك (للـ Prompt رقم 9) | not updating for 2 days |

<a id="prompt"></a>

### ⚡ Prompt واحد شامل: ملخص الصبح

ده الـ widget الأساسي اللي في الريل. وصّل Google Calendar و Gmail الأول، وبعدين املا والصق:

```
Here are my details:
- Name: [YOUR NAME]
- Phone: [PHONE]
- City: [CITY]
- Ready by: [TIME] every day
- Text on the widget: [LANGUAGE]
- Look: [STYLE]

Make me a large home screen widget called "Morning brief".

1. It needs both Google Calendar and Gmail, and a widget can use only one connected app directly. So set up a daily scheduled task that prepares the content before [TIME] and sends it to the widget.
2. Show, in this order:
   - A short greeting with my name and today's date.
   - Today's meetings from my calendar: time and title, next one highlighted. Maximum 4.
   - The 3 emails from the last 24 hours that most need me: sender and the subject in a few words. Skip newsletters and promotions.
   - One line with anything else I should know today: weather in [CITY], a deadline, or two meetings that overlap.
3. If there are no meetings or no important emails, say so in one friendly line. Never invent an event or an email.
4. Keep it readable from arm's length: large text, few words, no scrolling.
5. Show the time of the last update in small text.
6. Read only. Do NOT send, reply to, delete or change any email or event.

Before you build it, tell me in one line what will run every day and that it uses my plan's limits. Then build it and tell me the steps to add it to my [PHONE].
```

**بيعمل إيه؟** بيعمل scheduled task يلمّ مواعيدك وأهم إيميلاتك كل يوم، ويحطهم على الـ widget قبل ما تصحى.
**نصيحة:** لو الكلام طلع صغير أو زحمة، قوله في نفس الشات: "Make the text bigger and show only 3 meetings".

---

## 💬 الـ Prompts خطوة بخطوة

## 🗓️ 1. الاجتماع الجاي وزرار تدخل منه

ده أول Prompt بيتكتب على الشاشة في الريل. أبسط من ملخص الصبح، لأنه محتاج الـ Calendar بس.

```
Make me a medium home screen widget with my next meeting from Google Calendar:
- Title, start time, and a live "in X minutes" countdown.
- One short line with what I need to know, taken from the event description.
- A "Join" button that opens the meeting link. If there is no link, hide the button.
- If nothing is left today, show tomorrow's first meeting.
Text in [LANGUAGE]. Style: [STYLE]. Read only: do not change my calendar.
```

**بيعمل إيه؟** بيوريك الاجتماع الجاي وباقي عليه قد إيه، وبتدخل منه على طول.

---

## 💸 2. مصاريف الشهر من الـ Google Sheet

```
Make me a large home screen widget from my Google Sheet called "[SHEET NAME]".
First read the sheet and tell me which columns you will use for category and amount. Ask me if it is not clear.
Then show:
- Total spent this month, big, next to my budget of [BUDGET].
- A progress bar, and how much is left.
- The top 4 categories with their amounts.
- A clear warning when I pass 80% of the budget.
Numbers must come only from the sheet. Text in [LANGUAGE]. Style: [STYLE]. Read only: do not edit the sheet.
```

**بيعمل إيه؟** بيقرا الـ Sheet ويوريك صرفت كام وباقي كام.
**نصيحة:** خلّي الـ Sheet بسيط: عمود للبند، وعمود للمبلغ، وعمود للتاريخ.

---

## 🔥 3. عدّاد العادة اليومية

```
Make me a home screen widget to track one daily habit: [HABIT].
- A big number with my current streak in days.
- A button I tap once to mark today as done, and tap again to undo.
- A grid of the last 5 weeks, filled for the days I did it.
- If I miss a day, reset the streak but keep my best record.
Text in [LANGUAGE]. Style: [STYLE]. Keep the data on this phone only.
```

**بيعمل إيه؟** زرار واحد كل يوم، وبيحسبلك كام يوم ورا بعض.
**نصيحة:** البيانات دي محفوظة على موبايلك بس. لو مسحت البرنامج أو غيّرت الموبايل هتضيع.

---

## ✈️ 4. عد تنازلي للسفرية الجاية

```
Make me a home screen widget that counts down to my trip: [TRIP].
- Days left, very big.
- A packing checklist I can tick: start with 6 items that fit this trip.
- In the last 3 days, change the colour so I notice it.
Text in [LANGUAGE]. Style: [STYLE].
```

**بيعمل إيه؟** بيعد الأيام، ومعاه لستة الشنطة تعلّم عليها.

---

## ✅ 5. مهام النهارده

```
Make me a medium home screen widget with my 3 most important tasks for today.
- I can add a task, tick it when done, and the next one moves up.
- Show a small "2 of 3 done" counter.
- At midnight, move unfinished tasks to the new day and mark them.
Text in [LANGUAGE]. Style: [STYLE].
```

**بيعمل إيه؟** تلات مهام بس، عشان تخلصهم فعلاً.

---

## 📦 6. لأصحاب البيزنس: أرقام النهارده

```
I run [WORK]. Make me a home screen widget from my Google Sheet called "[SHEET NAME]" that shows:
- Number of orders today, and total sales today.
- A small comparison with the same day last week.
- How many orders are still not shipped.
First read the sheet, tell me which columns you will use, and ask me if anything is missing.
Numbers must come only from the sheet. Text in [LANGUAGE]. Style: [STYLE]. Read only: do not edit the sheet.
```

**بيعمل إيه؟** بتشوف أوردرات ومبيعات اليوم من غير ما تفتح أي حاجة.

---

## 💡 7. مش عارف تعمل إيه؟ خلّي Claude يقترح

```
I want useful home screen widgets, but I don't know which ones.
Ask me 5 short questions, one at a time, about my day, my work as [WORK], and what I check on my phone most.
Then suggest 5 widgets that fit me. For each one: what it shows, where the data comes from, the best size, and how often it needs to update.
Only suggest things a Claude widget can really do. Build the one I choose. Talk to me in [LANGUAGE].
```

**بيعمل إيه؟** بيسألك كام سؤال، وبعدين يقترح عليك widgets تناسب يومك.

---

## 🎨 8. غيّر الشكل

اكتبه في **نفس الشات** اللي عملت فيه الـ widget.

```
Keep the same data in this widget, but change the look: [STYLE].
Text in [LANGUAGE]. Make the most important number the biggest thing on it, remove anything I don't need at a glance, and make sure the text is clear in daylight.
Show me 2 options in words first, then build the one I pick.
```

**بيعمل إيه؟** بيغيّر الشكل من غير ما يلمس البيانات.

---

## 🛠️ 9. الـ widget مش بيتحدث أو فيه مشكلة

```
My widget "[WIDGET NAME]" on my [PHONE] has a problem: [PROBLEM].
Check it step by step: the connected app, the permission, the scheduled task if it has one, and my usage limits.
Tell me the most likely cause in simple words, then fix it. If I have to do something on the phone, give me the exact steps. Talk to me in [LANGUAGE].
```

**بيعمل إيه؟** بيدوّر على السبب ويصلحه.

---

## 🇪🇬 تقدر تكتبله بالمصري كمان

```
اعملي widget كبير على شاشة موبايلي اسمه "ملخص الصبح". أنا اسمي [اسمك] وساكن في [مدينتك].
عايزه يجهز كل يوم الساعة [الساعة]، وفيه:
- مواعيد النهارده من الـ Google Calendar، والميعاد الجاي يبقى باين.
- أهم 3 إيميلات في آخر 24 ساعة محتاجة رد مني. سيبك من الإعلانات.
- سطر واحد بأي حاجة لازم أعرفها، زي الجو أو ميعادين فوق بعض.
لو محتاج scheduled task عشان يجمع الـ Calendar والـ Gmail مع بعض، اعملها وقولي الأول.
الكلام بالمصري ومن اليمين للشمال، والخط كبير.
اقرا بس. متبعتش ومتمسحش ومتغيرش أي حاجة، ومتألفش ميعاد أو إيميل مش موجود.
```

---

## ⚠️ نصايح مهمة

- **افتح برنامج Claude مرة في الأسبوع على الأقل.** لو سبته أكتر من كده، الـ widget ممكن يبطّل يتحدث.
- **التحديث مش لحظي.** عادةً كل 15 لـ 60 دقيقة، والموبايل هو اللي بيقرر. متعتمدش عليه في حاجة مستعجلة، والـ timer اللي عليه مش بيرن.
- **برنامج متوصل واحد لكل widget.** عايز أكتر من برنامج؟ لازم scheduled task زي ملخص الصبح، وكل مرة بتشتغل بتتحسب من حدود اشتراكك.
- **لو شلت الـ widget، الـ scheduled task ممكن تفضل شغالة.** امسحها من Scheduled.
- **مش كل البرامج بتنفع.** أغلب برامج البنوك والصحة والرياضة مش مدعومة. الـ Google Sheets شغال.
- **خصوصيتك:** أي حد ماسك موبايلك هيشوف اللي على الشاشة. متحطش حاجة حساسة، وغطّي الأسماء لو هتصوّر الشاشة.

## 🚀 الخلاصة

| قبل | بعد |
|---|---|
| تفتح 3 برامج عشان تعرف يومك | بصّة واحدة على الشاشة |
| تدوّر على برنامج widgets يناسبك | توصف اللي عايزه في رسالة |
| مصاريفك في Sheet مش بتفتحه | قدامك طول اليوم |
| شكل ثابت مش عاجبك | تغيّره بجملة |

---

لو استفدت، تابعني عشان فيه Prompts وأتمتة أكتر جاية 🔥

**Steven Tawfik — Vida AI** · [steventawfik.com](https://steventawfik.com) · Instagram [@steventawfik](https://www.instagram.com/steventawfik)

<sub>شرح غير رسمي، ومش تابع لـ Anthropic. المعلومات من Claude Help Center في ديسمبر 2026، وممكن تتغير.</sub>
