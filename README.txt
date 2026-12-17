خطوات التشغيل:
1) افتح EduPlatform.csproj في Visual Studio 2022 (يحتاج .NET 8 SDK).
2) عدّل ConnectionString في appsettings.json حسب السيرفر عندك.
3) Tools > NuGet Package Manager > Package Manager Console:
      Add-Migration InitialCreate
      Update-Database
4) شغّل F5.
أكواد تسجيل المدرسين: الأدمن بيولّد كود لكل مدرس من قايمة "أكواد المدرسين" (الكود بيتستخدم مرة واحدة).

----------------------------------------------------------------------
إضافات التحديث الأخير
----------------------------------------------------------------------
* قبل التشغيل: شغّل Update-Database (فيه Migration جديد: AddAttendanceLogsAndNotes).
* بروفايل الطالب للمدرس: الطلاب ← اضغط على اسم أي طالب (درجات، حضور، مصاريف، ملاحظات، سجل تعديلات).
* صفحة "سجلي" للطالب: حضوره ودرجاته ومصاريفه (قراءة فقط).
* التصدير: من صفحة المجموعة أو الداشبورد ← "تصدير Excel".
* نسيت كلمة المرور: محتاجة إعداد SMTP. من غيره الصفحة بتقول للمستخدم يكلّم الإدارة،
  والأدمن لسه يقدر يعمل "كلمة سر مؤقتة" من صفحة المستخدمين.

إعداد الحاجات السرية بدون ما تتكتب في الملفات (مهم قبل ما ترفع المشروع على GitHub):
   cd EduPlatform
   dotnet user-secrets init
   dotnet user-secrets set "AdminEmail" "your-admin@email.com"
   dotnet user-secrets set "Smtp:Host" "smtp.gmail.com"
   dotnet user-secrets set "Smtp:User" "you@gmail.com"
   dotnet user-secrets set "Smtp:Password" "app-password"
   dotnet user-secrets set "Smtp:From" "you@gmail.com"
وفي السيرفر الحقيقي استخدم متغيرات البيئة بنفس الأسماء (Smtp__Host, AdminEmail, ...).
