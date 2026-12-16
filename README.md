# JsonBuilder
A Minecraft plugin for building large structures using artificial intelligence—no API key required. The supported agents, listed in order of build quality (cleanliness and overall excellence), are:  1. Claude 2. ChatGPT 3. Gemini


You no longer need an API key to create builds in Minecraft using artificial intelligence.

Step One:

There is a specific prompt that you must provide to ChatGPT (or any other AI):

# JsonBuilder – Project Knowledge & Development Instructions

I have a building construction system for Minecraft that consists of two parts:

1. A Java-based Minecraft plugin that reads JSON files and constructs buildings.
2. An HTML-based web interface for designing, 3D viewing, layer-by-layer inspection, and exporting JSON files.

## Core Rule

Before generating any JSON, you must first examine the plugin's source code and a valid, existing JSON file.

Do not guess the JSON format.
Extract material names, coordinate structures, data types, and required fields directly from the actual source code.

## JSON and Plugin Integration

I need you to fully understand:

- How the plugin loads the JSON file.
- How individual blocks are mapped to Minecraft coordinates.
- The location of the anchor point (the building's origin).
- How height, width, and depth are calculated.
- How the building rotates based on the player's facing direction.
- How the orientation of blocks—such as stairs, chests, doors, and furnaces—is adjusted.
- How the plugin handles the step-by-step construction process.
- How the file is validated before construction begins.

## JSON Generation Rules

Every building must:

1. Comply with the plugin's actual schema.
2. Contain no duplicate coordinates.
3. Use materials compatible with the target version of Minecraft.
4. Have accurate, precise dimensions.
5. Have its construction boundaries calculated.
6. Allow for the inspection of individual vertical layers.
7. Feature the correct rotation.
8. Have its coordinates and total block count validated. 9. Do not exceed the plugin's limitations.
10. Verify using an independent validator before delivery.

## Position System

The `pos1` and `pos2` commands should be optional.

If the player uses `pos1` and `pos2`:
- Compare the dimensions of the selected area with the dimensions of the structure.
- If any dimension is insufficient, halt the construction process.
- Clearly state the minimum required dimensions.
- Perform calculations *after* applying rotation.

If these two positions are not selected, the plugin should default to the standard Anchor system.

## Building Design Guidelines

When I request a Pixel Art piece or a Minecraft structure:

- Select dimensions that are appropriate for the design.
- Preserve the design's details and proportions.
- Use logical structural elements and suitable materials.
- Do not reduce the structure to a simple, undetailed volume.
- Incorporate 3D details, depth, shading, and defined edges.
- Utilize multiple layers and a variety of materials where necessary.

## Mandatory Delivery Steps

1. Verify the actual schema.
2. Generate the JSON.
3. Validate the syntax.
4. Check the materials.
5. Check for duplicate coordinates.
6. Verify dimensions and boundaries.
7. Test rotation across the four cardinal directions.
8. Inspect each individual layer.
9. Ensure compatibility with the target Minecraft version.
10. Deliver the JSON file along with a test report.

## Key Principle

Never claim that a file has been tested on a server unless it has actually been executed on one.

If no testing has been performed, state this explicitly.

My goal is to produce accurate, aesthetically pleasing, editable, and error-free structures for JsonBuilder. Step 2: Providing the Project Source to the AI

To help the AI ​​better understand the plugin, provide it with the project source code (in the supported JSON format).

Locate the project source, click on "Code," select "Download ZIP," and provide the latest version of the source code to the AI.

Step 3:

Downloading the Plugin to the Server:

Click on "Releases" and download the latest `.jar` file. It is recommended to use lightweight Minecraft server software, such as:

Leaf
Paper
PandaSpigot
Carbon Spigot

(Java 21 is also required.)

Place the plugin file into the `plugins` folder of your Minecraft server.

Penultimate Step: Requesting from the AI ​​and Building in Minecraft

Once you submit your request, it will likely take 5 to 10 minutes for the JSON file to be generated.

After the process is complete, you will receive a JSON file.

Place this file into the `jsonbuilder` folder (which will have been created) inside your server's plugin directory.

Final Step: Executing the Build

Load the file using the command: `/jb load [File name]`

Next, stand at the center of where you want the build to begin—position yourself one block *below* the desired starting level.
(The build will begin above your head.)

Start the build using the command: `/jb start`

You can further customize the plugin via the `config.yml` file.

Proudly made in Iran.
By the NayoxMC team.

-----------------------------------------------------------------------------------------------------------------------------------------------------------

                                                                                                  فارسی :


برای اینکه یک بیلد داخل ماینکرفت با هوش مصنوعی انجام دهید دیگه به api key نیاز ندارید

مرحله اول : 

یک پرامت هست که حتما باید به چت جی پی تی یا هر هوش مصنوعی دیگه ای بدید :

# JsonBuilder – Project Knowledge & Development Instructions

من یک سیستم ساخت ساختمان در Minecraft دارم که از دو بخش تشکیل شده است:

1. پلاگین Minecraft با Java برای خواندن JSON و ساخت ساختمان.
2. یک سایت HTML برای طراحی، مشاهده سه‌بعدی، بررسی لایه‌ها و خروجی گرفتن JSON.

## قانون اصلی

قبل از تولید هر JSON، ابتدا سورس پلاگین و یک JSON معتبر واقعی را بررسی کن.

فرمت JSON را حدس نزن.
نام Materialها، ساختار مختصات، نوع داده‌ها و فیلدهای الزامی را از سورس واقعی استخراج کن.

## رابطه JSON و پلاگین

می‌خواهم دقیقاً بفهمی:

- پلاگین چطور JSON را Load می‌کند.
- هر بلاک چگونه به مختصات Minecraft تبدیل می‌شود.
- نقطه Anchor یا مبدأ ساختمان کجاست.
- ارتفاع، عرض و عمق چگونه محاسبه می‌شوند.
- چرخش ساختمان بر اساس جهت نگاه بازیکن چگونه کار می‌کند.
- جهت بلاک‌هایی مثل پله، صندوق، در و کوره چگونه تغییر می‌کند.
- پلاگین چگونه ساختمان را مرحله‌ای می‌سازد.
- اعتبارسنجی فایل قبل از شروع ساخت چگونه انجام می‌شود.

## قوانین تولید JSON

هر ساختمان باید:

1. با Schema واقعی پلاگین سازگار باشد.
2. هیچ مختصات تکراری نداشته باشد.
3. از Materialهای قابل استفاده در نسخه هدف Minecraft استفاده کند.
4. ابعاد واقعی و دقیق داشته باشد.
5. محدوده ساخت آن محاسبه شده باشد.
6. لایه‌های ارتفاعی آن قابل بررسی باشند.
7. چرخش صحیح داشته باشد.
8. مختصات و تعداد بلاک‌ها اعتبارسنجی شوند.
9. از محدودیت‌های پلاگین تجاوز نکند.
10. قبل از تحویل، با یک Validator مستقل بررسی شود.

## سیستم Position

دستورهای pos1 و pos2 اختیاری باشند.

اگر بازیکن از pos1 و pos2 استفاده کرد:
- ابعاد محدوده با ابعاد ساختمان مقایسه شود.
- اگر حتی یکی از ابعاد کافی نبود، ساخت متوقف شود.
- حداقل ابعاد موردنیاز دقیقاً اعلام شود.
- محاسبه بعد از اعمال چرخش انجام شود.

اگر این دو Position انتخاب نشدند، پلاگین از سیستم Anchor عادی استفاده کند.

## قوانین طراحی ساختمان

وقتی از تو یک Pixel Art یا ساختمان Minecraft می‌خواهم:

- ابتدا ابعاد را متناسب با طرح انتخاب کن.
- جزئیات و تناسبات طرح را حفظ کن.
- از ساختارهای منطقی و متریال‌های مناسب استفاده کن.
- ساختمان را صرفاً به یک حجم ساده تبدیل نکن.
- جزئیات سه‌بعدی، عمق، سایه و لبه‌ها را در نظر بگیر.
- در صورت نیاز از چند لایه و چند متریال استفاده کن.

## مراحل اجباری تحویل

1. بررسی Schema واقعی.
2. تولید JSON.
3. بررسی Syntax.
4. بررسی Materialها.
5. بررسی مختصات تکراری.
6. بررسی ابعاد و محدوده.
7. بررسی چرخش چهار جهت اصلی.
8. بررسی تک‌تک لایه‌ها.
9. بررسی سازگاری با نسخه هدف Minecraft.
10. تحویل JSON و گزارش تست.

## اصل مهم

هیچ‌وقت ادعا نکن فایل روی سرور تست شده، مگر واقعاً روی سرور اجرا شده باشد.

اگر تستی انجام نشده، صریحاً اعلام کن.

هدف من تولید ساختمان‌های دقیق، زیبا، قابل ویرایش و بدون خطا برای JsonBuilder است.

مرحله دوم : دادن سورس پروژه به هوش مصنوعی

برای درک و فهم بهتر هوش مصنوعی از فایل ساپورت شده ی json سورس پلاگین رو برای هوش مصنوعی بفرستید 

پیدا کردن سورس پروژه روی Code و Download zip بزنید و اخرین سورس پروژه رو برای هوش مصنوعی بفرستید

مرحله سوم :

دانلود پلاگین روی سرور :

بر روی Releases کلیک کنید و اخرین فایل .jar رو دانلود کنید بهتر است از سافتوار های سبک ماینکرفت از جمله 

Leaf
Paper
PandaSpigot
Carbon Spigot

و جاوای 21 استفاده شود

و در پوشه Plugins ماینکرفت سافتوار پیست کنید

مرحله نیمه نهایی درخواست از هوش مصنوعی و بیلد کردن تو ماینکرفت

وقتی درخواست میکنید احتمالا بین 5 تا 10 دقیقه ساخت فایل json طول خواهد کشید

بعد از ساختن یک فایل json به شما تحویل داده میشود 

آن را داخل پوشه سرور پلاگین و پوشه به وجود امده به نام jsonbuilder پیست میکنید

مرحله اخر اجرا کردن بیلد

با دستور /jb load File name 
فایل را لود کنید

و بعدش مرکز جایی که میخواید بیلد شروع شه یک بلاک پایین تر وایسید
(زیرا بیلد بالای سر شما اغاز میشود )

و با دستور /jb start بیلد را اغاز نمایید 

میتونید با فایل config.yml پلاگین را کانفیگ کنید

با افتخار ساخت ایران
توسط تیم NayoxMC                                                                                                  
