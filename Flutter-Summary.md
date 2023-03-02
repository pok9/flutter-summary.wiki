# Introduction to Dart
## `Introduction to Dart`
ข้อดีของ ภาษา `Dart` 3 อย่าง
1. เป็นภาษาที่ซัพพอร์ตโดย google
   - google ก็ใช้ `dart` ใน backend อยู่แล้วก่อนหน้านี้ แล้วก็ได้นำ `dart` มาใช้ในโลก  flutter ด้วยเช่นกัน
2. `dart` เป็นภาษาที่ฟรี และ open source
   - หมายความว่าทุกคนสามารถนำ `dart` มาใช้ได้และสามารถ contribute(มีส่วนช่วย)เพื่อช่วยให้ตัวภาษามีความแข็งแรงมากยิ่งขึ้น
3. `dart` เป็นภาษาที่เร็วบนทุกแพลตฟอร์ม
   - เช่น mobile,web,backend
***
## `Basic Dart Program`

`Dart sample` 

`Dart is similar to modern world language, friendly for all developers` Dart เป็นภาษาที่คล้ายกับภาษาในโลกสมัยใหม่ และเป็นมิตรต่อนักพัฒนาทุกคน

<img width="499" alt="image" src="https://user-images.githubusercontent.com/47868032/221341915-70c75299-9482-4894-a875-08c1c6e223aa.png">

เขียนภาษา `dart` บน web dartpad.dav ได้ https://dartpad.dev

<img width="600" alt="image" src="https://user-images.githubusercontent.com/47868032/219943190-4704fb54-81cb-440a-968e-2013932bc966.png">

***

## `Built-in Types in Dart`
ตัวแปรประเภทต่างๆที่มีในภาษา dart
1. Numbers ตัวเลข
2. Strings ตัวอักษร 
3. Booleans ค่าตรรกะ True,false
4. Lists เก็บเป็นรูปแบบ collection ต่างๆ
5. Set (math set) เหมือนตัวคณิตศาสตร์ 
6. Map (key-value) 
***
## `Type - Number(ตัวเลข)`
ในโลกข้อ `dart`  ตัวเลขแบ่งเป็น 2 ประเภท คือ 
1. เลขที่เป็นจำนวนเต็ม `integer` 
2. เลขที่เป็นทศนิยม `double(floating point)`
<img width="283" alt="image" src="https://user-images.githubusercontent.com/47868032/219944204-022d3319-9513-4365-90de-7aa0e8828524.png">

ใน dart ถ้าไม่รู้ว่าจะใช้ int หรือ double ใช้เป็น `Num(dynamic)` แทนก็ได้ `Num` เป็นได้ทั้ง `int` และ `double`
***
## `Type - Strings`
String เป็นพวกค่าตัวอักษรต่างๆที่เราเก็บในตัวแปร การสร้าง string ใน dart สามารถสร้างได้หลายวิธี ใช้ `single quotes(')` หรือ `double quotes(")` ก็ได้

<img width="490" alt="image" src="https://user-images.githubusercontent.com/47868032/219944764-5dedbe09-9f07-4ffc-a148-2510c21cf1bd.png">

`String Concatenation(ต่อ string)`

<img width="916" alt="image" src="https://user-images.githubusercontent.com/47868032/219945033-c53d9d94-f92c-4374-a52a-48793f43962f.png">

`Multi-line String(สร้าง string หลายบรรทัด)`

<img width="865" alt="image" src="https://user-images.githubusercontent.com/47868032/219945004-9574f89b-96b9-4e59-b72b-5810acd575a7.png">

`String Interpolation`

<img width="379" alt="image" src="https://user-images.githubusercontent.com/47868032/219945320-548575bf-ba07-4f30-bcc1-5fdd3c801d46.png">

***

## `Type - Booleans`
`Booleans` จะมีค่า `True` หรือ `False` Syntax ของ `Dart` ที่ไว้สร้าง `Booleans` คือ `bool`

<img width="328" alt="image" src="https://user-images.githubusercontent.com/47868032/219949800-bfaef701-9a17-4350-9666-ac2c122eebe0.png">

***
## `Type - Lists`
`List construction(การสร้าง List)`

<img width="297" alt="image" src="https://user-images.githubusercontent.com/47868032/219962390-66b16bfe-4320-49ca-904b-d462803f3354.png">

`List concatenation(การต่อ List)`

<img width="307" alt="image" src="https://user-images.githubusercontent.com/47868032/219962505-ee62c6b9-efa5-48cb-bf42-67a6303093c4.png">

`Collection if`

<img width="480" alt="image" src="https://user-images.githubusercontent.com/47868032/219962725-8392243d-8f4a-44c0-bb8e-cce38c2f3a51.png">

`Collection for`

<img width="499" alt="image" src="https://user-images.githubusercontent.com/47868032/219962931-a97e7c78-4811-43bf-9481-7a2fc40db37f.png">

***
## `Type - Set`
`Set construction(การสร้าง Set)`

<img width="452" alt="image" src="https://user-images.githubusercontent.com/47868032/219963339-507eefc4-29c9-4b5a-b2bf-4ef69e4fcb60.png">

`Set operation`

<img width="258" alt="image" src="https://user-images.githubusercontent.com/47868032/219963614-dee22945-3faa-4bc5-9cbd-93128d35a782.png">
<img width="402" alt="image" src="https://user-images.githubusercontent.com/47868032/219963923-c82fbb05-2985-49de-91ad-a9dded78c2ec.png">

***
## `Type - Maps`
`Key-Valure data structure`

`Map construction(การสร้าง Map)`

`สร้าง map ได้ 2 วิธี`

`วิธีที่ 1`

<img width="400" alt="image" src="https://user-images.githubusercontent.com/47868032/220026333-f5b9d505-2b8d-4bbf-845a-86ba13ae69f1.png">

`วิธีที่ 2`

<img width="400" alt="image" src="https://user-images.githubusercontent.com/47868032/220026690-44531cac-3f2b-4742-a6f5-e12cfc4a3d9e.png">

`Map operation`

<img width="429" alt="image" src="https://user-images.githubusercontent.com/47868032/220028532-977d8750-bc5a-4b09-8c71-81168849f054.png">

***
## `Dart Variables`
ใน dart สร้าง variable ได้ 2 แบบ คือ 1.แบบระบุ type 2.ไม่ระบุ type

<img width="400" alt="image" src="https://user-images.githubusercontent.com/47868032/220263665-f18b735a-8f7e-4464-b2ca-369f8cf0cd01.png">

`Default value`

<img width="446" alt="image" src="https://user-images.githubusercontent.com/47868032/220264351-45cb1b32-7a8c-4724-a205-8dbacc801b73.png">

`Nullable`
สร้างตัวแปรที่ไม่มีค่าเริ่มต้น แบบให้โค้ดรันได้

<img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/220265032-3e6ed6ff-ccca-48a1-9b4e-8a76b54b5bb7.png">

`Late Variables`

ถ้าไม่อยากใช้ Nullable เพราะตัวแปรของเราจะการมีแอดค่าในอนาคต แค่ตัวที่สร้างยังไม่มีค่า ให้ใช้ keyword `late`

<img width="500" alt="image" src="https://user-images.githubusercontent.com/47868032/220266313-caa15a59-8b96-40f5-8f5b-479dc196b28d.png">

***
## `Constant Variables`
`constant Variables` ใน dart มีอยู่ 2 keyword คือ `1.Final` `2.Const`

`Compile Error`

<img width="400" alt="image" src="https://user-images.githubusercontent.com/47868032/220536598-a52c317d-2ba0-4a35-8eb9-f2998f6691ec.png">

`ความแตกต่าง Final กับ Const`

`Final` จะไม่สามารถเปลี่ยนแปลงได้ค่าได้ตอน runtime 

`Const` จะไม่สามารถเปลี่ยนแปลงได้ตั้งแต่ตอน Compile เลย

`Final = runtime`
`Const = compile-time`

<img width="400" alt="image" src="https://user-images.githubusercontent.com/47868032/220539457-e6ab6815-aae3-4c82-a725-a8db98d393b7.png">

***

## `Dart Functions`

<img width="500" alt="image" src="https://user-images.githubusercontent.com/47868032/220641792-ad720705-bd6d-487a-9a79-6fbb7c266df2.png">

`main() function`

main() เป็น function พื้นฐานของ dart ที่จะถูก run เป็นอย่างแรกใน dart application

<img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/220635819-e14b1e35-9043-4ac2-8d2b-b89c9d6cfa9f.png">

`Anonymous functions`

Anonymous function หรือฟังก์ชันไม่มีชื่อ คือฟังก์ชันที่ถูกสร้างขึ้นโดยไม่ต้องตั้งชื่อฟังก์ชัน และมักถูกใช้ในการส่งเป็น arguments หรือเป็น callback ให้กับฟังก์ชันอื่นๆ

ในตัวอย่าง anonymous function คือ (item) { print(item); } ที่ถูกใช้เป็น callback ให้กับฟังก์ชัน forEach() ของ list.

<img width="450" alt="image" src="https://user-images.githubusercontent.com/47868032/220639329-f2fad19e-9b97-4eb2-a022-1d90375bfcc4.png">

`Function as a parameter`

function ที่ pass parameter ให้กับคนอื่นอีกทีนึง

<img width="450" alt="image" src="https://user-images.githubusercontent.com/47868032/220643664-a684e4e5-2b5c-40be-9475-df4c14b16e4b.png">

***

## `Dart Operators`

`Unary operators`

> Operator ที่มีข้างเดียว

<img width="284" alt="image" src="https://user-images.githubusercontent.com/47868032/220936463-5f00106e-312d-405d-9252-f72629a585af.png">

`Arithmetic operators(เครื่องหมายทางคณิตศาสตร์)`

> `+ (plus) บวก` `- (minus) ลบ` `* (multiply) คูณ` `/ (divide) หาร` `% (modulo) การหารเอาเศษ` `~/ (integer division) หารปัดเศษ`

   
`Logocal operators`

> `A == B` `A != B` `A && B` `A || B`

   
`Conditional operators`

> `thisIsTrue ? thenThis : orThat`

> <img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/220938986-81917d34-9c5a-48a1-8c3d-6137792605d4.png">

***

## `Control Flow`

`if-else`

<img width="200" alt="image" src="https://user-images.githubusercontent.com/47868032/221198881-a73011c1-54af-49b9-b3cf-cd9329c97894.png">

`For Loops`

<img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/221199611-23851262-df05-49fe-b299-3c15bad0c9c5.png">

`While Loops`

<img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/221200093-d6514231-c5e5-4d89-8689-4e46325c1bb8.png">

`Do-While Loops`

<img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/221203784-fcea89dc-4787-49d8-9798-1581f95f3576.png">

`Switch & Case`

<img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/221205248-89d28ea4-7de6-4498-b643-17775cb2dd0e.png">

***

## `Dart Classes`

`Data`

<img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/221212418-dcce2c30-997b-49ee-9de0-92e78126a077.png">

`Functions`

<img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/221213625-53ec370b-737c-488d-8664-046faa02dc88.png">

`Every object is an instance of a class` อ็อปเจคทุกอย่างที่อยู่ใน`dart`มาจาก`class`ทั้งหมด *เพราะ`dart`มีคอนเซ็ป`oop`ค่อนข้างครอบคลุมมาก

`Variable operator(ตัวดำเนินการตัวแปร)`

ตัวแปรใน`dart`ไม่ว่าจะเป็น`type`อะไรก็ตามถือว่าเป็น`class`หมดเลย

<img width="300" alt="image" src="https://user-images.githubusercontent.com/47868032/221216055-e780071a-d98f-40ca-b911-67ac560ae3b0.png">

`Class construction`

`Object`ใน`dart`สามารถสร้างได้หลายวิธีเช่น

<img width="300"  alt="image" src="https://user-images.githubusercontent.com/47868032/221225907-f21958f7-7bfb-4f87-87da-71c852f071d4.png">
<img width="300"  alt="image" src="https://user-images.githubusercontent.com/47868032/221226744-d1e6cf12-c8f3-426d-94a7-53b20a9a0a44.png">


***

# Introduction to Dart
## `Introduction to Dart`

ทำความรู้จักกับ`flutter` ว่า framework flutter คืออะไร โครงสร้างหน้าต่างเป็นยังไง แล้วทำไมนักพัฒนาถึงเลือกใช้ flutter ทำ application 

***

## `Flutter Advantages(ข้อดีของ Flutter)`

`About This Section`
1. Introduction to Flutter
2. Flutter Architecture
   - Framework Structure
3. Anatomy of Flutter Application
   - Application Structure
4. Flutter's Development Tools

`Flutter`
1. `flutter`เป็น UI Toolkit ที่สร้างและพัฒนาโดย google
2. `flutter`เป็น framework ที่ใช้ภาษา dart เอาภาษา dart มาเขียนโค้ด ui จะกายเป็นตัว framework flutter
3. ตัว Application ที่เขียนด้วย `flutter` จะถูก complied ให้เป็น native code *Application จะได้ความสามารถเทียบเท่ากับตัว Application ที่พัฒนาด้วย code native

`Fast Development`
1. `flutter`รอบรับการเขียนด้วย`ide`หรือ`code editor`หลายตัว เช่น `VS Code`,`Android Studio`
2. `flutter`มีความสามารถ`Hot Reload`เมื่อไหร่ที่แก้ไข`code`แล้วกด`save` codeที่เราเห็นมันถูกส่งไปที่`application`ทันที โดยที่ไม่ต้อง compliy app ใหม่
3. `flutter`รอบรับ`Hot Restart`เมื่อไหร่ที่เราใช้`application`ไปถึงระยะนึง ถ้าเราอยากล้างมันทั้งหมดไปจุดแรกเริ่มที่เราเขียน`app`เราก็สามารถกดปุ่ม`Hot restart`เพื่อให้ตัว`application`กลับไปอยู่`state`แรกเริ่มได้

`Expressive Beautiful UIs`

`flutter`เรียกได้ว่าเป็น`framework`ที่ช่วยให้สร้าง`ui`ได้อย่างสวยงาม เพราะว่า`flutter`มองว่าตัว`application`ก็เหมือนผ้าใบ1ผืน เราสามารถจะวาดจะเขียนอะไรลงไปผ้าใบก็ได้ หรือเราจะเอา `component` ต่างๆที่คนอื่นเขาทำไว้แล้วเอามาใช้ใน `application` ของเราก็เหมือนแค่เอามาแปะบนผ้าใบของเรา เราก็จะได้ `application` หน้าตาสวยงาม โดยที่เขียนโค้ด`ui`ค่อยข้างน้อย เพราะว่า `flitter` จัดการส่วนที่เหลือให้หมดแล้ว

`Native Performance`

`flutter applicaiton` จะถูก `complied` ให้เป็น `native code` และเอาไป run บนแพลตฟอร์มแแต่ละอัน แปลว่าไม่ว่า`code` flutter จะ`run`อยู่บน`ios`,`android`,`desktop` ก็สามารถได้ `performance` ที่เทียบเท่าก็`applicaiton`ที่เขียนด้วยตัว`native code`

***

## `Flutter Architecture and Anatomy(โครงสร้างและส่วนประกอบของ Flutter)`

`flutter framework` หลักๆประกอบไปด้วย 3ส่วน
1. `Framework` ที่เขียนด้วยภาษา `dart`
<img width="500" alt="image" src="https://user-images.githubusercontent.com/47868032/221401146-6a543072-b451-43dd-8cda-64e857b43af9.png">

2. `Engine` ที่เขียนด้วย`C/C++` ที่ทำหน้าที่ในส่วนของการ`Render`ต่างๆ
<img width="500" alt="image" src="https://user-images.githubusercontent.com/47868032/221401179-f47c5487-bafd-4bd0-9102-08a453084d42.png">

3. `Embedder` จะลงลึกลงไป ถ้าสมมุติต้องการเชื่อมต่อกับแพลตฟอร์มต่างๆหรือว่าตัว`framework`เอง ต้องมีการพูดคุยกับ`CPU`หรือว่า`Thread`ต่างๆ ในส่วนนี้ก็จะเป็นในส่วนของ`Embedder`
<img width="500" alt="image" src="https://user-images.githubusercontent.com/47868032/221401453-0757741c-0303-4958-be4d-3a1f03f65d63.png">

ประกอบ 3 ส่วนรวมกันก็จะเป็น`Flutter framework`ขึ้นมา 1อัน

<img width="500" alt="image" src="https://user-images.githubusercontent.com/47868032/221401496-47112c93-cdfe-4768-87cb-25b77a690657.png">

หลักๆ`dev flutter` จะ `focus` แค่ส่วน`Franework`ที่เขียนด้วยภาษา`dart` ข้างในก็จะประกอบไปด้วย`widgets`ต่างๆ หรือว่าการใช้งาน`Animation`การ`Paint`การ`Press`การ`Render`

`Flutter App`

หลักการทำงาน `Flutter Application`

<img width="550" alt="image" src="https://user-images.githubusercontent.com/47868032/221401913-df514ac8-7eb1-451a-a6b6-052335749892.png">

สมมุติว่าผู้ใช้ทำการกดที่บนหน้าจอ`Application`ของเราสิ่งที่เกิดขึ้นก็คือ ตัวมือถือจะได้รับสัญญาณก่อนว่าผู้ใช้กดที่ตรงไหนในหน้าจอของเรา ซึ่งในส่วนนี้ตัวระบบปฏิบัติการหรือ`os`จะเป็นคนจัดการให้และจะทำการส่งมาที่ตัว`Flutter Application`ของเราในฐานะนักพัฒนา`flutter` เราก็แค่เขียนว่า ถ้าสมมุติมีการกดเกิดขึ้นที่ตรงไหนเราจะมี`logic`อะไร จะทำอะไรซึ่ง`code`ตรงนี้ ก็คือ`code`ที่เขียนด้วยภาษา`dart` และเราก็แค่ส่งผลนี้กลับออกมาให้กับผู่ใช้เห็นผ่านทางตัว`os`อีกทีนึง ในรูปตัวอย่าง เมื่อผู้ใช้กดปุ่มบวก(+) ตัว`Flutter Application`เราก็จะได้ทำการรับสัญญาณมาว่าผู้ใช้กดที่ปุ่มบวก(+) เราก็จะทำการเรียก`logic` เราจะบวกเลข จากนั้นเราก็บอกให้`flutter`อัปเดตหน้าตา`ui` ผู้ใช้ก็จะเห็น`ui`ที่อัปเดตแล้ว

***

## `Flutter Development Tools`

เครื่องมือใช้พัฒนา`application flutter` หลักๆแบ่งออกเป็น 2 กลุ่ม

`กลุ่มที่1.` `SDK(software deverlopment kit)`เป็นชุดพื้นฐานที่เอามาสร้างแอป หลักๆก็จะมี `Flutter SDK`,`(iOS) Xcode`,`(Android) SDK`

`กลุ่มที่2.` `IDE/Code Editor` ซึ่ง`flutter`รอบรับ`IDE`หลายอัน ก็จะมี`Android Studio`/`VS Code`/`Dartpad`/`Flutter Plugin`

`Flutter SDK`

เราสามารถติดตั้งได้ จาก https://flutter.dev/

***

# Widgets
## `Intro to Widgets`

`About this section`
1. `What is Widgets` วิตเจ็ตคืออะไร
2. `Basic Widgets` วิดเจ็ตพื้นฐาน
3. `Layout Widgets` วิดเจ็ตที่ใช้สำหรับจัดเรียงหรือจัดวางองค์ประกอบต่างๆ
4. `Scrolling Widgets` วิดเจ็ตที่เกี่ยวกับการเลื่อน


***

## `What is Flutter Widget`

`What are Widgets?(วิดเจ็ต คือ อะไร)`
1. `widget`คือหน่วยที่เล็กที่สุดของตัว`ui component`แปลว่า ในระดับที่เล็กที่สุดที่เราสามารถเขียนโค้ดออกมาได้มันคือ`widget`
2. `widget` สามารถประกอบกับ `widget` อันอื่นได้กลายเป็น `widget` ที่ใหญ่ขึ้น
3. ใน `flutter` เกือบทุกอย่างเป็น `widget`

`Flutter Application` ถือว่าเป็น`1 widget`อันใหญ่เช่นเดียวกัน

<img width="213" alt="image" src="https://user-images.githubusercontent.com/47868032/221767654-64e1fe15-e78a-4d9c-a65d-11f6cea676b7.png">

ทั้งหน้าก็ถือว่าเป็นอีก`1 widget`

<img width="206" alt="image" src="https://user-images.githubusercontent.com/47868032/221767919-446d4196-8d13-4014-96b4-c93f27bf1c19.png">

`ในหน้าก็สามารถแบ่งย่อยเป็นส่วนต่างๆได้` 

`ด้านบน` มี `menu` ข้างในมี`text`อยู่ ตัว`menu`เองก็คือ`1 widget` ที่สามารถใส่อะไรเข้าไปข้างในก็ได้ แล้วตัว`text`ก็คือข้อความมันเป็นอีก`1 widget` ที่เอามาประกอบกับตัว`menu`

`ตรงกลาง` มีกล่อง1อัน ที่เราใส่ข้อความเข้าไป2ชุด ชุดแรกจะอยู่ด้านบน ชุดที่สองจะอยู่ถัดลงมา ซึ่งตัวกล่องก็ถือว่าเป็น`widget`ที่สามารถใส่ของเข้าไปได้ และตัวข้อความก็ถือเป็นอีก`1 widget`

`ด้านล่าง` ตรงปุ่มที่สามารถกดได้ ปุ่มก็ถือว่าเป็น`widget`ที่เราจะใส่อะไรเข้าไปข้างในก็ได้ เพียงแค่ให้สามารถกดได้แค่นั้น ซึ่งในเคสนี้เรามีปุ่มที่มี`icon(+)`อยู่ ซึ่งตัว`icon`ก็ยังเป็น`widget`

ก็จะเห็นว่าทั้ง`application`หรือว่าทั้งหน้าหรือว่าในทุกๆส่วนมันเป็น`widget`หมดเลย เพราะว่าตัว`flutter application` ค่อนข้างใช้งาน`widget`เป็นหลัก

<img width="206" alt="image" src="https://user-images.githubusercontent.com/47868032/221770557-2a1b0dab-c8d4-40f0-abb8-891c9bfddd36.png">

***
## `How to Create Widget`

`Key Concept`

ในตัวอย่างจะมีกล่องอันนึงที่ชื่อว่า`Container` ซึ่ง`Container`ก็คือ`widget`ประเภทนึงที่สามารถใส่`widget`อะไรเข้าไปข้างในก็ได้ ในตัวอย่างจะใส่`Container`เข้าไปอันแรก ข้างใน`Container`จะมี`widget`อีกอันนึงชื่อว่า`Column` ซึ่ง`Column`ก็เป็นกล่องอีกประเภทนึง แล้วเราก็เอากล่อง2อันนี้มาซ้อนกัน ก็จะเห็นว่า`Column`ก็จะถูกใส่ให้กับตัว`Constructor`ของ`Container`ไปที่คำว่า`child`ลูกของ`Container`ก็จะมี`Column`อยู่และข้างใน`Column`ก็จะมี`widget`อยู่2ตัว รับตัวแปรเข้ามาเป็น`children` ก็คือเป็น`widget`มากกว่า1อัน ในที่นี้มันก็คือ`list`ของ`widget` ก็จะมีตัวแปรอยู่2อัน ก็จะมี`Text`คำว่า`Hello`กับ`Text`คำว่า`World` ก็คือเราสร้าง`widget`ขึ้นมาแล้วเราเอามาประกอบกันให้เป็น`list`แล้วก็เอาไปใส่`parameter`ของตัว`children` ซึ่งก็จะตรง`concept`ของตัว`widget`ใน`flutter`ว่า ทุกหน่วยที่เล็กที่สุดมันเป็น`widget` ในตัวอย่าง เล็กที่สุดก็คือตัว`Text` 
`Text`ที่มีคำว่า`Hello`อยู่ก็คือ`1 widget` `widget`เองสามารถประกอบกันเองเป็นอีก`widget`นึงได้ ก็คือมันได้`widget`ที่ใหญ่ขึ้นมา เช่นตัว`Column`หรือว่า`Container`ที่สามารถรับ`widget`อื่นๆเข้ามาอยู่ข้างในตัวเองได้นั้นเอง สิ่งที่แตกต่างกันก็จะเห็นได้ว่าชื่อหรือว่า`syntax`ที่เราเขียนมันจะค่อนข้างตรงตัว ถ้าสมมุติว่า`widget`นั้นสามารถมีลูกได้แค่1ชิ้นมันก็จะใช้คำว่า`child` ถ้ามีลูกได้มากกว่า1ชิ้นก็ใช้คำว่า`children`

<img width="720" alt="image" src="https://user-images.githubusercontent.com/47868032/221875552-d1cb47b6-19d1-44cc-b577-2bda6af435b6.png">

`How to Create a Widget`

ใน`class`ของ`widget`ทุกๆอันใน`flutter`มันจะมี`function`หนึ่งชื่อว่า`function build`ซึ่ง`function build`จะ`return` `widget`ออกมาตาม`syntax` `function`ภาษา`dart`ก็คือ
`return type`จะอยู่ด้านหน้าก็จะเป็น`Widget`ชื่อ`function`ชื่อว่า`build`ข้างในก็จะมี`BuildContext` ซึ่งทุกๆ`widget`ถ้าเราไปดู`code`ก็จะเห็นว่าทุก`widget`ต้องมี`function`นี้เสมอ เพราะว่า ตัว`class`นี้จะทำหน้าที่สร้างตัว`widget`ขึ้นมานั้นเอง เพราะฉนั้น`key word`ที่สำคัญที่เราต้องมองหาใน`widget`ของ`flutter`ก็คือตัว`function build` เพราะว่ามันคือส่วนที่บ่งบอกว่า`widget`เราหน้าตาเป็นยังไงหรือว่ามันจะทำอะไรได้บ้างนั้นเอง

<img width="720" alt="image" src="https://user-images.githubusercontent.com/47868032/222344788-704a7838-fcde-4670-a86d-16244a849a13.png">

`Breakdown`

<img width="720" alt="image" src="https://user-images.githubusercontent.com/47868032/222440891-ea03dd10-a8cb-4964-9dfb-104847e54e61.png">

***
## `Widget Examples`
<img width="600" alt="image" src="https://user-images.githubusercontent.com/47868032/222450038-ef83bfbc-d614-4f15-88fa-09f6e65de826.png">

***
## `Basic Widgets`
<img width="203" alt="image" src="https://user-images.githubusercontent.com/47868032/222450515-fe5383d2-7003-453e-a05d-260a934e8d22.png">

`Text`

![x](https://user-images.githubusercontent.com/47868032/222451249-bed7ffc4-ee3f-4822-b7f5-230d3e216f0b.png)

`ElevatedButton`

<img width="689" alt="image" src="https://user-images.githubusercontent.com/47868032/222451581-18657493-f661-4b7a-a236-ea3434157c77.png">

`Icon`

<img width="750" alt="image" src="https://user-images.githubusercontent.com/47868032/222452018-6b030180-8e51-489c-af81-e9df46107269.png">

`Image`

<img width="753" alt="image" src="https://user-images.githubusercontent.com/47868032/222452360-1d5091eb-211a-4abb-a489-eb34675cb4c4.png">

`Row, Column`

![x](https://user-images.githubusercontent.com/47868032/222452869-00dafe2d-67f8-448b-ab96-dd9e5cef20a7.png)

`Container`

<img width="746" alt="image" src="https://user-images.githubusercontent.com/47868032/222453017-4f6e7c92-f795-4ef8-8fd1-e3ce1486cdad.png">

`AppBar`

<img width="764" alt="image" src="https://user-images.githubusercontent.com/47868032/222453205-71e3e9f9-ae47-41f2-9c4e-3523532a8951.png">

`Scaffold`

![x](https://user-images.githubusercontent.com/47868032/222454071-c66f2d6d-177f-4ba5-b20d-e36d809eb965.png)

***
## `Layout Widgets`

`Layout Widgets`หรือ `widget`ที่เป็นกล่องที่เราสามารถใส่ลูกเข้าไปข้างในได้แล้วมันจะทำการจัดเรียงให้กับเรา ซึ่งจะแบ่งเป็น2กลุ่มย่อยเล็กๆคือ 
1. `Single-child Layout Widgets` คือตัวกล่องที่สามารถใส่ลูกได้แค่1ตัว
2. `Muti-child Layout Widgets` คือตัวกล่องที่สามารถใส่ลูกได้มากกว่า1ตัว
***






























 





