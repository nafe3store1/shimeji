# Shimeji Desktop: الكود الكامل + الكائن الكلاسيكي (Shimeji-ee)

نسخة كاملة من كود **Shimeji-ee** (فورك `DalekCraft2/Shimeji-Desktop`، شغّال على JDK 25) مع مجموعة صور الكائن الكلاسيكي كاملة، عشان نشتغل منها ونبني عليها أي كائنات جديدة.

> النسخة الإنجليزية الأصلية من الـREADME محفوظة زي ما هي في [`README.en.md`](README.en.md).

## إيه ده؟

Shimeji برنامج سطح مكتب: كائن صغير بيمشي وينط ويتسلق حواف الشاشة والنوافذ، وبيتشّد بالماوس، وبيقعد ويستريح لوحده. الكود هنا هو Shimeji-ee (النسخة الإنجليزية المحسّنة) بكل الفوركات اللي اتحسّنت منه:

- **الأصل:** Shimeji، Yuki Yamada / [Group Finity](https://web.archive.org/web/20160901003054/http://www.group-finity.com/Shimeji/)
- **Shimeji-ee:** الترجمة الإنجليزية والإضافات، Kilkakon ومجتمع Shimeji
- **الفورك ده:** `DalekCraft2/Shimeji-Desktop`، تحديث من JRE 6 لـ JDK 25، دعم لينكس (من `asdfman/linux-shimeji`) وماك (`nonowarn/shimeji4mac`)، تحويل البناء من Ant لـ Maven، وإصلاحات كتير

## الرخصة والحقوق

الملف [`LICENSE.txt`](LICENSE.txt) محفوظ زي ما هو بالحرف، ومحدش غيّر فيه حاجة:

- Copyright (c) 2009-2011 **Yuki Yamada**، رخصة من نوع zlib/libpng: الاستخدام والتعديل وإعادة التوزيع مسموحين (حتى في تطبيق تجاري)، بشرطين: **ما تدّعيش إنك صاحب البرنامج الأصلي**، و**لو عدّلت في الكود لازم تعلن إنك عدّلت**.
- كود Shimeji-ee نفسه، **New BSD** زي ما مكتوب في الـREADME الأصلي.

الملفات [`originalreadme.txt`](originalreadme.txt) و[`kilkakon.txt`](kilkakon.txt) و[`changelog.txt`](changelog.txt) و[`readme.txt`](readme.txt) محفوظة زي ما هي، وفيها نسب الحقوق وملاحظات كل فورك.

## هيكل الريبو

```
src/main/java/        كود Java (123 ملف)، com/group_finity/mascot + hqx
src/main/resources/   موارد الكود
conf/                 actions.xml و behaviors.xml و Mascot.xsd وملفات اللغات
img/Shimeji/          الكائن الكلاسيكي: shime1.png … shime46.png + banner.bmp
img/KuroShimeji/      كائن تاني (نسخة Kuro) بنفس الـ46 إطار
pom.xml               بناء Maven
README.md             الملف ده (عربي)
README.en.md          الـREADME الأصلي بالإنجليزي
```

## الكائن بيتكوّن من إيه؟

الكائن = **مجلد صور + ملفين XML**، مفيش كود:

1. **مجلد صور** (مثلاً `img/Shimeji/`) فيه `shime1.png … shime46.png`، كل ملف ده إطار واحد من حركة الكائن. اسم المجلد هو اسم الكائن اللي بيظهر في القائمة.
2. **`conf/actions.xml`**، بيقول كل إطار بيتعرض امتى: اسم الأكشن، نوعه، الإطارات بالترتيب، مدة كل إطار (بالميلي ثانية)، والسرعة اللي الكائن بيتحرك بيها، ونقطة التثبيت (`ImageAnchor`).
3. **`conf/behaviors.xml`**، بيقول الأكشنات بتتختار إزاي: احتمالات كل سلوك، وكل سلوك بيودّي لأنهي سلوك بعده، وفي أنهي حالة (على الأرض، على الحيطة، على السقف، على نافذة).

## الإطارات الكلاسيكية: كل إطار وبيتعمل إيه

الأسماء دي متطابقة مع `conf/actions.xml` الحالي. الجدول مطلّع من الملف نفسه، مش من الذاكرة.

| الإطار | الأكشن اللي بيستخدمه |
|---|---|
| `shime1.png` | `Stand`, `Walk`, `Run`, `Dash`, `Pinched`, `Resisting` |
| `shime2.png` | `Walk`, `Run`, `Dash` |
| `shime3.png` | `Walk`, `Run`, `Dash` |
| `shime4.png` | `Falling` |
| `shime5.png` | `Pinched`, `Resisting` |
| `shime6.png` | `Pinched`, `Resisting` |
| `shime7.png` | `Pinched` |
| `shime8.png` | `Pinched` |
| `shime9.png` | `Pinched` |
| `shime10.png` | `Pinched` |
| `shime11.png` | `Sit`, `SitAndLookAtMouse`, `SitAndSpinHeadAction` |
| `shime12.png` | `ClimbWall` |
| `shime13.png` | `GrabWall`, `ClimbWall` |
| `shime14.png` | `ClimbWall` |
| `shime15.png` | `SitAndSpinHeadAction` |
| `shime16.png` | `SitAndSpinHeadAction` |
| `shime17.png` | `SitAndSpinHeadAction` |
| `shime18.png` | `Bouncing`, `Tripping` |
| `shime19.png` | `Bouncing`, `Tripping` |
| `shime20.png` | `Creep`, `Tripping` |
| `shime21.png` | `Sprawl`, `Creep` |
| `shime22.png` | `Jumping` |
| `shime23.png` | `GrabCeiling`, `ClimbCeiling` |
| `shime24.png` | `ClimbCeiling` |
| `shime25.png` | `ClimbCeiling` |
| `shime26.png` | `SitAndLookUp`, `SitAndLookAtMouse`, `SitAndSpinHeadAction` |
| `shime27.png` | `SitAndSpinHeadAction` |
| `shime28.png` | `SitAndSpinHeadAction` |
| `shime29.png` | `SitAndSpinHeadAction` |
| `shime30.png` | `SitWithLegsUp` |
| `shime31.png` | `SitWithLegsDown`, `SitAndDangleLegs` |
| `shime32.png` | `SitAndDangleLegs` |
| `shime33.png` | `SitAndDangleLegs` |
| `shime34.png` | `WalkWithIe`, `RunWithIe` |
| `shime35.png` | `WalkWithIe`, `RunWithIe` |
| `shime36.png` | `FallWithIe`, `WalkWithIe`, `RunWithIe` |
| `shime37.png` | `ThrowIe` |
| `shime38.png` | مش مستخدم في actions.xml الحالي |
| `shime39.png` | مش مستخدم في actions.xml الحالي |
| `shime40.png` | مش مستخدم في actions.xml الحالي |
| `shime41.png` | مش مستخدم في actions.xml الحالي |
| `shime42.png` | مش مستخدم في actions.xml الحالي |
| `shime43.png` | مش مستخدم في actions.xml الحالي |
| `shime44.png` | مش مستخدم في actions.xml الحالي |
| `shime45.png` | مش مستخدم في actions.xml الحالي |
| `shime46.png` | مش مستخدم في actions.xml الحالي |

إطارات `shime38` لحد `shime46` مش مستخدمة في `actions.xml` الحالي، سايبينها موجودة عشان أي كائن جديد يقدر يستخدمها.

## الأكشنات في `conf/actions.xml`

| الأكشن | النوع | بيعمل إيه | الإطارات (والمدة بالميلي ثانية) |
|---|---|---|---|
| `Look` | Embedded | كود جوه (مش صور)، بيخلي الكائن يبص في اتجاه | مفيش صور |
| `Offset` | Embedded | كود جوه، بيزحزح الرسمة عن نقطة التثبيت | مفيش صور |
| `Stand` | Stay | واقف في مكانه | `shime1.png` (250) |
| `Walk` | Move | بيمشي على الأرض | `shime1.png` (6) `shime2.png` (6) `shime1.png` (6) `shime3.png` (6) |
| `Run` | Move | بيجري على الأرض | `shime1.png` (2) `shime2.png` (2) `shime1.png` (2) `shime3.png` (2) |
| `Dash` | Move | بيجري بسرعة (اندفاع) | `shime1.png` (2) `shime2.png` (2) `shime1.png` (2) `shime3.png` (2) |
| `Sit` | Stay | قاعد | `shime11.png` (250) |
| `SitAndLookUp` | Stay | قاعد وبص لفوق | `shime26.png` (250) |
| `SitAndLookAtMouse` | Stay | قاعد وبيبص على الماوس (فوق/تحت) | `shime26.png` (250) `shime11.png` (250) |
| `SitAndSpinHeadAction` | Animate | قاعد وبيلف راسه يمين وشمال | `shime26.png` (5) `shime15.png` (5) `shime27.png` (5) `shime16.png` (5) `shime28.png` (5) `shime17.png` (5) `shime29.png` (5) `shime11.png` (5) |
| `SitWithLegsUp` | Stay | قاعد ورجليه مرفوعة | `shime30.png` (250) |
| `SitWithLegsDown` | Stay | قاعد ورجليه منزّلة | `shime31.png` (250) |
| `SitAndDangleLegs` | Stay | قاعد ومرجّح رجليه | `shime31.png` (5) `shime32.png` (15) `shime31.png` (5) `shime33.png` (15) |
| `Sprawl` | Stay | ممدد/منبطح على الأرض | `shime21.png` (250) |
| `Creep` | Move | بيزحف على الأرض | `shime20.png` (28) `shime20.png` (4) `shime21.png` (4) `shime21.png` (4) `shime21.png` (24) |
| `GrabCeiling` | Stay | ماسك سقف الشاشة | `shime23.png` (250) |
| `ClimbCeiling` | Move | بيتسلق سقف الشاشة | `shime25.png` (16) `shime25.png` (4) `shime23.png` (4) `shime24.png` (4) `shime24.png` (16) `shime24.png` (4) `shime23.png` (4) `shime25.png` (4) |
| `GrabWall` | Stay | ماسك حيطة الشاشة | `shime13.png` (250) |
| `ClimbWall` | Move | بيتسلق حيطة الشاشة | `shime14.png` (16) `shime14.png` (4) `shime12.png` (4) `shime13.png` (4) `shime13.png` (16) `shime13.png` (4) `shime12.png` (4) `shime14.png` (4) `shime14.png`  … |
| `FallWithIe` | Embedded | بيقع وهو شايل نافذة | `shime36.png` (250) |
| `WalkWithIe` | Embedded | بيمشي وهو شايل نافذة | `shime34.png` (6) `shime35.png` (6) `shime34.png` (6) `shime36.png` (6) |
| `RunWithIe` | Embedded | بيجري وهو شايل نافذة | `shime34.png` (2) `shime35.png` (2) `shime34.png` (2) `shime36.png` (2) |
| `ThrowIe` | Embedded | بيرمي النافذة اللي شايلها | `shime37.png` (40) |
| `Jumping` | Embedded | بينط | `shime22.png` (250) |
| `Falling` | Embedded | بيقع في الهوا | `shime4.png` (250) |
| `Bouncing` | Animate | بيرتد بعد ما يقع | `shime18.png` (4) `shime19.png` (4) |
| `Tripping` | Animate | بيتعثر وهو بيجري | `shime19.png` (8) `shime18.png` (4) `shime20.png` (4) `shime20.png` (10) `shime19.png` (4) |
| `Pinched` | Embedded | ممسوك ومتشنّد من نصه | `shime9.png` (5) `shime7.png` (5) `shime5.png` (5) `shime1.png` (5) `shime6.png` (5) `shime8.png` (5) `shime10.png` (5) |
| `Resisting` | Embedded | ممسوك وبيحاول يقاوم | `shime5.png` (5) `shime6.png` (5) `shime5.png` (5) `shime6.png` (5) `shime1.png` (50) `shime5.png` (5) `shime6.png` (5) `shime5.png` (5) `shime6.png` (5) `shime … |

## إزاي تضيف كائن جديد (خطوة بخطوة)

1. **اعمل مجلد** جوه `img/` باسم الكائن، مثلاً `img/MyChar/`.
2. **حطّ الصور** فيه. أسهل طريق: انسخ `img/Shimeji/*.png` كلها وابدلها بصورك بنفس الأسماء (`shime1.png … shime46.png`). لو الأسماء مختلفة، لازم تعدّل `actions.xml` كل مكان فيه `Image="/shimeN.png"`.
3. **قيس الصور**: الكائن الكلاسيكي مقاسه **128×128** بكسل لكل إطار، و`ImageAnchor="64,128"`، يعني نقطة التثبيت في نص العرض وآخر الارتفاع (عند رجليه). لو صورك مقاسها مختلف، غيّر `ImageAnchor` لكل `Pose` بشكل مناسب، وإلا الكائن هيبان طاير أو غرقان في الأرض.
4. **انسخ الـXML**: خد نسخة من `conf/actions.xml` و`conf/behaviors.xml` وعدّل فيها. (أبسط طريقة: نفس الملفات المشتركة، والصور بس هي اللي تتغيّر.)
5. **جرّب**: شغّل التطبيق من الكود (`com.group_finity.mascot.Main`) واختار الكائن الجديد من قائمة الكائنات. لو ظهر مقلوب أو مقطوع، المشكلة في `ImageAnchor` أو في اتجاه الصورة الأصلية (الكود بيقلب الصورة أفقياً لوحده لما الكائن يمشي في الاتجاه التاني).
6. **لو ضفت أكشن جديد**: لازم يكون له `Name` في `actions.xml`، و`Behavior` بنفس الاسم في `behaviors.xml`، وإلا السلوك مش هيتنفّذ.

## الحركة بتتختار إزاي؟ (`conf/behaviors.xml`)

- كل `<Behavior Name="X" Frequency="N">` بيربط اسم أكشن في `actions.xml` باحتمال اختياره.
- **الاختيار بالوزن مش بالترتيب**: البرنامج بيجمع `Frequency` لكل السلوكيات المتاحة في اللحظة دي، وبيختار رقم عشوائي من المجموع. يعني `Frequency="100"` و`Frequency="1"` معناهم إن الأول بيحصل 100 مرة مقابل كل مرة للتاني، مش إنه أول واحد في القائمة.
- **`Frequency="0"`** معناها إن السلوك ده مش بيتختار عشوائياً أبداً؛ بيوصل له بس من `NextBehaviorList` بتاع سلوك تاني، أو من حدث (زي `ChaseMouse` و`Fall`).
- **`NextBehaviorList`**: بعد ما السلوك يخلص، بيتختار اللي بعده من القائمة دي (بنفس نظام الوزن). `Add="false"` معناها إن القائمة دي **بس** هي المتاحة، و`Add="true"` معناها إن السلوكيات العامة برضه داخلة في الاختيار معاها.
- **`<Condition Condition="#{...}">`**: بيتحدد بيه السلوكيات المتاحة حسب حالة الكائن، على الأرض، على الحيطة، على السقف، على نافذة، الماوس فوق ولا تحت. اللي شرطه مش متحقق مش بيتحسب في الاختيار خالص.
- **`Duration`**: حد أقصى لزمن تشغيل الأكشن (بالتِكات). `Duration` جوه الـ`Pose` حاجة تانية، مدة عرض الإطار بالميلي ثانية.
- **`Hidden="true"`**: السلوك مش بيظهر في قائمة الكائن بالزر اليمين، لكنه شغّال عادي.
- **لو مفيش أي سلوك متاح** (كل الأوزان صفر أو كل الشروط مش متحققة)، الكائن بيتحط فوق الشاشة وبيقع (`Fall`).

## بناء وتشغيل سريع

```bash
# محتاج JDK 25 و Maven
mvn package
java -jar target/mascot-*.jar
```

المتطلبات الكاملة (ويندوز/ماك/لينكس) موجودة في [`README.en.md`](README.en.md).
