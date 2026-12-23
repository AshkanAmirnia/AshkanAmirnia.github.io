<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
  <link rel="stylesheet"
        href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
  <style>
     
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background-image: url('image_1.jpg');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  background-color: #091d33;
  color: #fff;
}

/* Main container */
.container {
  width: 94%;
  max-width: 1500px;
  margin: 0 auto;
  padding: 30px 20px 50px;
  text-align: center;
  box-sizing: border-box;
}

/* New Header */
.header {
  width: 94%;
  max-width: 1500px;
  margin: 30px auto 0;
  padding: 40px 50px;

  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 30px;

  background-color: rgba(16, 42, 67, 0.94);
  border: 1px solid rgba(212, 175, 112, 0.4);
  border-radius: 16px;
  box-sizing: border-box;

  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.25);
}

.header-info {
  text-align: left;
  flex: 1;
}

.welcome-text {
  color: #d4af70;
  font-size: 15px;
  letter-spacing: 1px;
  margin: 0 0 12px;
}

.header h1 {
  font-size: 38px;
  margin: 10px 0;
  color: #ffffff;
}

.header h2 {
  font-size: 20px;
  font-weight: normal;
  color: #d4af70;
  margin: 10px 0;
}

.research-fields {
  font-size: 15px;
  color: #e0e0e0;
  line-height: 1.7;
}

.header-quote {
  font-family: Georgia, serif;
  font-style: italic;
  font-size: 17px;
  color: #f0e6d2;
  margin-top: 25px;
  line-height: 1.8;
}

.header-profile {
  width: 180px;
  height: 180px;
  object-fit: cover;
  border-radius: 50%;
  border: 3px solid #d4af70;
  flex-shrink: 0;
}

/* Tabs */
.tab-container {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 30px;
}

.tab-button {
  background-color: rgba(9, 29, 51, 0.85);
  color: #ffffff;
  border: 1px solid #d4af70;
  padding: 10px 20px;
  cursor: pointer;
  font-size: 16px;
  transition: 0.3s;
  border-radius: 6px;
}

.tab-button:hover {
  background-color: rgba(212, 175, 112, 0.25);
}

.tab-button.active {
  background-color: #d4af70;
  color: #091d33;
  font-weight: bold;
}

/* Tab content */
.tab-content {
  display: none;
  background-color: rgba(20, 36, 56, 0.96);
  padding: 30px;
  border: 1px solid rgba(212, 175, 112, 0.35);
  border-radius: 12px;
  line-height: 1.8;
}

.tab-content.active {
  display: block;
}

.tab-content p {
  font-size: 17px;
  line-height: 1.9;
}

h1, h2, h3 {
  margin-bottom: 20px;
}

p {
  margin-bottom: 10px;
}

.left-align {
  text-align: left;
}

.justify {
  text-align: justify;
}

.section-divider {
  border-top: 1px solid rgba(212, 175, 112, 0.5);
  margin: 25px 0;
}

/* Contact */
.contact-section {
  text-align: center;
  padding: 20px;
}

.contact-section a {
  color: #d4af70;
  text-decoration: none;
  transition: color 0.3s ease;
}

.contact-section a:hover {
  color: #ffffff;
  text-decoration: underline;
}

.social-links {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 30px;
  margin-top: 20px;
  flex-wrap: wrap;
}

.social-links a {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  font-size: 17px;
  font-weight: bold;
}

.social-links a i {
  font-size: 25px;
}

.contact-section p i {
  font-size: 20px;
  margin-right: 8px;
}

/* Mobile */
@media (max-width: 768px) {
  body {
    background-attachment: scroll;
  }

  .header {
    flex-direction: column-reverse;
    text-align: center;
    padding: 30px 20px;
  }

  .header-info {
    text-align: center;
  }

  .header h1 {
    font-size: 30px;
  }

  .header-profile {
    width: 140px;
    height: 140px;
  }

  .container {
    width: 96%;
    padding: 20px 10px 35px;
  }

  .tab-content {
    padding: 20px;
  }

  .tab-button {
    font-size: 14px;
    padding: 10px 12px;
  }
}









    /* --- استایل‌های مربوط به تب‌ها --- */
    .tab-container {
      display: flex;
      justify-content: center;
      margin-bottom: 30px;
      border-bottom: 20px;
    }
    .tab-button {
      background-color: rgba(0, 0, 0, 0.6);
      color: #fff;
      border: 1px solid #fff;
      padding: 10px 20px;
      cursor: pointer;
      font-size: 16px;
      transition: 0.3s;
      margin: 0 5px;
      border-radius: 5px 5px 0 0;
    }
    .tab-button:hover {
      background-color: rgba(255, 255, 255, 0.2);
    }
    .tab-button.active {
      background-color: #fff;
      color: #000;
      font-weight: bold;
    }
    .tab-content {
      display: none; /* در حالت عادی همه بخش‌ها مخفی هستند */
      background-color: rgba(20, 36, 56, 0.96); /* پس‌زمینه تیره برای خوانایی بهتر متن */
      padding: 25px;
      border-radius: 8px;
    }
    .tab-content.active {
      display: block; /* فقط بخش فعال نمایش داده می‌شود */
    }

  /* Contemporary History Book Club */

.bookclub-box {
  background-color: rgba(16, 42, 67, 0.85);
  border: 1px solid rgba(212, 175, 112, 0.65);
  border-left: 4px solid #d4af70;
  border-radius: 12px;
  padding: 25px;
  margin-top: 30px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.15);}
.bookclub-box h3 {color: #d4af70; font-size: 22px; margin-top: 0; margin-bottom: 15px;}
.bookclub-box h3 i {margin-right: 10px;}
.bookclub-box p {color: #e8e8e8; font-size: 16px; line-height: 1.8;}
.bookclub-button {
  display: inline-block;
  color: #d4af70;
  border: 1px solid #d4af70;
  border-radius: 6px;
  padding: 8px 18px;
  margin-top: 15px;
  text-decoration: none;
  transition: 0.3s;}
.bookclub-button:hover {background-color: #d4af70; color: #091d33;} 


  /* ============================== */
/* Books & Reflections            */
/* ============================== */

.books-heading {
  text-align: center;
  color: #d4af70;
  font-family: Georgia, serif;
  font-size: 30px;
  margin-bottom: 15px;}

.books-intro {text-align: center;
  color: #e0e0e0;
  max-width: 850px;
  margin: 0 auto 35px;
  line-height: 1.8;}

.book-card {display: flex;
  align-items: flex-start;
  gap: 25px;
  background-color: rgba(16, 42, 67, 0.85);
  border: 1px solid rgba(212, 175, 112, 0.4);
  border-left: 4px solid #d4af70;
  border-radius: 12px;
  padding: 25px;
  margin: 25px 0;
  text-align: left;}

.book-cover {width: 150px;
  height: auto;
  border-radius: 6px;
  object-fit: contain;
  flex-shrink: 0;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);}

.book-info {flex: 1;
  min-width: 0;}

.book-title { color: #d4af70; font-family: Georgia, serif; font-size: 24px; margin: 0 0 10px;}
.book-author {color: #e0e0e0; font-style: italic;}
.book-category {color: #d4af70; font-size: 14px; margin-bottom: 15px;}
.book-review summary {display: inline-block;cursor: pointer;color: #d4af70;border: 1px solid #d4af70;
  padding: 8px 18px;border-radius: 6px;
  margin-top: 15px;transition: 0.3s;}
.book-review summary:hover {background-color: #d4af70; color: #091d33;}
.review-content {margin-top: 25px; padding-top: 20px; border-top: 1px solid rgba(212, 175, 112, 0.4);
  line-height: 2;overflow-wrap: break-word;}
.review-content h4 {color: #d4af70; font-size: 20px;}
.persian-text {direction: rtl;text-align: right;font-family: Tahoma, Arial, sans-serif;line-height: 2.2;}

/* Mobile version */
@media (max-width: 768px) {
  .book-card {flex-direction: column;align-items: center;padding: 20px;}
  .book-cover {width: 130px;}
  .book-info {width: 100%;}
  .book-title {font-size: 21px;}}

   
  </style>
</head>
<body>







<header class="header">
  <div class="header-info">
    <p class="welcome-text">Welcome / خوش آمدید</p>
    <h1>Ashkan Amirnia</h1>
    <!-- <h2>ML Researcher</h2>-->
    <p class="research-fields">
      Reinforcement Learning | Deep Learning | Computer Vision | Production Planning
    </p>
    <p class="header-quote">
      Engineer by training, Researcher by nature,
      Artist at heart.
    </p>
  </div>
  <img src="AA.png"
       alt="Ashkan Amirnia"
       class="header-profile">
</header>












 
  <div class="container">
   <!-- <img src="Ashkan.jpg" alt="Profile Picture" class="profile">-->
 <!-- <div class="personal-quote">-->
   <!-- <p>Engineer by training,</p>-->
   <!-- <p>Researcher by nature,</p>-->
   <!-- <p>Artist at heart...</p>-->
  <!-- </div>*/-->
    <!-- دکمه‌های تب‌ها -->
    <div class="tab-container">
      <button class="tab-button active" onclick="openTab(event, 'about')">About Me</button>
      <button class="tab-button" onclick="openTab(event, 'education')">Education</button>
      <button class="tab-button" onclick="openTab(event, 'skills')">Skills</button>
      <button class="tab-button" onclick="openTab(event, 'hobbies')">Hobbies</button>
      <button class="tab-button" onclick="openTab(event, 'notes')">Notes</button>    
    </div>

    <!-- محتوای تب اول: About Me -->
    <div id="about" class="tab-content active">
      <div class="left-align justify">
        <h3>About Me</h3>
        <p>During my teenage years, I discovered a magazine focused on science and technology called <i>Danestaniha</i>. After reading a few editions, I became a fan of the magazine. It not only provided entertainment but also ignited my interest in the world of science and technology. This fascination led me to pursue a degree in electronic engineering at the university, a field closely associated with technology. In my final year of undergraduate studies, I was introduced to Artificial Intelligence (AI), and my interest in this field deepened. Motivated by this passion, I pursued a Master's degree in AI, specializing in real-time computer vision, at Sharif University of Technology. Throughout my years of study, I successfully completed various courses related to AI, including image processing, machine learning, machine vision, computer vision in intelligent environments, parallel programming, data mining, and advanced statistical analysis. After obtaining my master's degree, I garnered valuable experience by working as a machine learning engineer and consultant for several years, contributing to diverse industrial projects. Since the summer of 2022, I have been pursuing my Ph.D. under the supervision of Professor Samira Kivanpour. My research focuses on developing machine learning algorithms for human-robot collaboration disassembly planning. My objective is to develop autonomous models capable of making real-time decisions based on dynamic conditions. In essence, tackling machine learning challenges is not just a job for me; it is a hobby that I truly enjoy.</p>
      </div>
    </div>

    <!-- محتوای تب دوم: Skills -->
<div id="skills" class="tab-content">
  <div class="left-align">

    <h3>Technical Skills</h3>
    <ul>
      <li>Programming: Python, C/C++, Matlab</li>
      <li>Data Analysis Libraries: Pandas, TensorFlow, Pytorch, Scikit Learn, OpenCV, NetworkX, LangChain, Albumentations</li>
      <li>Operating Systems: Windows, Ubuntu, Raspbian</li>
      <li>Parallel Programing libraries: CUDA</li>
      <li>Cloud Computing: Microsoft Azure</li>
    </ul>

    <h3>Soft Skills</h3>
    <ul>
      <li>Teamwork</li>
      <li>Project Management</li>
      <li>Storytelling</li>
    </ul>

    <h3>Languages</h3>
    <ul>
      <li>Persian: Native</li>
      <li>English: Full professional proficiency</li>
      <li>Spanish: Limited working proficiency</li>
      <li>French: Limited working proficiency</li>      
    </ul>
    
      </div>
    </div>


    <!-- محتوای تب سوم: Education -->
    <div id="education" class="tab-content">
      <div class="left-align">
        <h3>Education</h3>
        <ul>
          <li>PhD in Polytechnique Montreal 2022-2025</li>
          <li>Master of Engineering in Sharif university 2016-2019</li>
          <li>Bachelor of Science in Shahid chamran university 2012-2016</li>
        </ul>
      </div>
    </div>



    <!-- محتوای تب چهارم: Hobbies -->
    <!-- Hobbies -->
<div id="hobbies" class="tab-content">
  <div class="left-align">

    <h3>Hobbies</h3>

    <ul>
      <li>Painting and drawing</li>
      <li>Taking long walks in nature</li>
      <li>Reading novels and Persian poetry</li>
      <li>Watching movies and listening to music</li>
    </ul>

    <!-- Contemporary History Book Club -->
    <div class="bookclub-box">
      <h3>
        <i class="fa-solid fa-book-open"></i>
        Contemporary History Book Club
      </h3>
      <p>
        I currently facilitate an online book club 
        dedicated to contemporary history, where we 
        explore historical events, exchange perspectives, 
        and engage in meaningful discussions.
      </p>
      <p>
        If you share an interest in history and would 
        like to join us, feel free to get in touch!
      </p>
      <a href="mailto:ashkan.amirnia@polymtl.ca?subject=History%20Book%20Club"
         class="bookclub-button">
        <i class="fa-solid fa-envelope"></i>
        Contact Me to Join
      </a>
    </div>
  </div>
</div>







    <!-- محتوای تب دوم: Notes -->
    <!-- Books & Reflections -->

<div id="notes" class="tab-content">
  <h2 class="books-heading">
    <i class="fa-solid fa-book-open"></i>
    اشکان در جست و جوی معنا
  </h2>

  <p class="books-intro">
    Beyond my academic and professional activities,
    I enjoy exploring literature, history, and different
    perspectives on human life and society.
    This section is dedicated to my personal reflections,
    reading notes, and reviews of books I have read.
  </p>

  <!-- Book 1 -->

  <article class="book-card">

    <img src="one-hundred-years.jpg"
         alt="One Hundred Years of Solitude"
         class="book-cover"
         loading="lazy">
    <div class="book-info">
      <h3 class="book-title">
        One Hundred Years of Solitude
      </h3>
      <h3 lang="fa" dir="rtl">
        صد سال تنهایی
      </h3>
      <p class="book-author">
        Gabriel García Márquez
      </p>
      <p class="book-category">
        Literature
      </p>
      <p>
        Personal reflections on the novel.
      </p>
      <details class="book-review">
        <summary>
          <i class="fa-solid fa-book-open"></i>
          Read My Reflections
        </summary>

        <div class="review-content persian-text"
             lang="fa" dir="rtl">

          <h4>معرفی کتاب</h4>

          <p>
            - بدون شک یکی از شاهکارهای ادبیات جهان. روی جلد نسخه ی ترجمه شده ی این کتاب با ترجمه ی بهمن فرزانه یک جمله نوشته شده راجع به این کتاب از ناتالیا گینزبورگ نویسنده ی ایتالیایی. ((اگر حقیقت داشته باشد که می گویند رمان مرده است یا در احتضار است، پس همگی از جای برخیزیم و به این آخرین رمان سلام بگوییم.)) بنظرم خیلی جمله ی درستیه در توصیف این رمان. 
 </p>       
 
             <p>
           - مارکز توی این کتاب رئالیسم جادویی معروف خودش رو به اوج می رسونه. این کتاب داستان زندگی ۶ نسل از اعضای خانواده بوئندیا در یک مکان خیالی به نام ماکوندا است. شروع این کتاب با هجرت خوزه آرکادیو بوئندیا و همسرش اورسولا به همراه گروهی از دوستانشون از زادگاهشون ریوچاست به دلیل قتلی که خوزه آرکادیو بوئندیا مرتکب شده بود و علت این قتل هم این بوده که خوزه آرکادیو بوئندیا و اورسولا به دلیل ازدواج فامیلی که انجام دادن این گروه مهاجر با رهبری خوزه آرکادیو بوئندیا به مکانی برسن در کنار یک رودخانه.  خوزه آرکادیو بوئندیا تصمیم میگیره که اینجا متوقف بشن و شهری به نام ماکوندا رو شکل بدن. این شروع این داستان بود و این کتاب روایت میکنه ۱۰۰ سال تاریخ ماکوندا و ۶ نسل خاندان بوئندیا که در این ۱۰۰ سال اینجا زندگی می کنن و در این ۱۰۰ سال ما شاهد رشد و توسعه ی ماکوندا یا ورود کولی ها، فناوری های مختلف، مهاجران خارجی و غیره هستیم.
</p>
<p>
- مارکز در این ۱۰۰ سال نه فقط داستان زندگی اعضای این خانواده بلکه نظرات فلسفی، اجتماعی، و حتی سیاسی خودش رو بیان میکنه. عنوان این کتاب هم خیلی جالبه ۱۰۰ سال تنهایی! نام این کتاب در زبان اصلی خودش که زبان اسپانیایی است Cien años de soledad و به انگلیسی ترجمه شده One hundred years of solitude. کلمه ی soledad یا به انگلیسی solitude به فارسی تنهایی ترجمه میشه. در زبان انگلیسی، کلمه ی loneliness هم به فارسی ترجمه میشه تنهایی ولی این دوکلمه ی بار معنایی متفاوتی دارند. loneliness یک بار معنایی منفی داره و به معنی تنهایی است که به زور به انسان تحمیل می کنن و دارای غم و اندوهه در این تنهایی. ولی کلمه ی soledad به معنای یک تنهایی انتخابیه، یک تنهایی گزینشی و یک جور خلوت درونی. وقتی به شخصیت های این کتاب نگاه می کنید نه فقط اعضای خاندان بوئندیا همه ی شخصیت هایی که در کتاب وجود دارند، آدم های تنهایی هستند. تنها به مفهموم soledad!

این کتاب اوج رئالیسم جادویی مارکز است و پر از اتفاقات بسیار عجیب از مرگ های غیر معمول, زندگی های جادویی و حتی شرایط جوی عجیب و غریب مثلا در یکی از بخش های کتاب در ماکندها باران شروع میکند به باریدن و چندین سال این بارندگی ادامه پیدا میکنم. یک نکته که راجع به خاندان بوئندیا وجود دارد اسامی عجیب و غریب آنها است. تمام پسرهای این خاندان نام هایشان یا خوزه آرکآدیو است یا آئرولیانو یا نام های دیگری که از این دوتا نام مشتق گرفته شده اند. نکته عجیبش اینه که پسرهایی که اسماشون خوزه آرکآدیو هست همه شان ویژگی های شخصیتی مشابه دارند و همینطور پسرهایی که اسماشون آئرولیانو است ویژگی های شخصیتی مشترک دارند. انگار ما شاهد یک چرخه انسانی هستیم که آدمهایی می آیند و می روند و متاسفانه هیچ کدام از اشتباهات خودشون و گذشتگان شان درس نمیگیرند و علیرغم اینکه فناوری، ارتباطات، و به طور کلی دنیا در ماکوندا تغییر میکنه، انگار این انسان هیچ وقت درس نمیگیره و مارکز یک جورهایی داره انسان رو روایت می کنه با همه نیکی ها و بدی هایش.
          </p>
        </div>
      </details>
    </div>
  </article>


 <!-- Book 1 -->

  <article class="book-card">
    <img src="one-hundred-years.jpg"
         alt="One Hundred Years of Solitude"
         class="book-cover"
         loading="lazy">
    <div class="book-info">
      <h3 class="book-title">
        One Hundred Years of Solitude
      </h3>
      <h3 lang="fa" dir="rtl">
        صد سال تنهایی
      </h3>
      <p class="book-author">
        Gabriel García Márquez
      </p>
      <p class="book-category">
        Literature
      </p>
      <p>
        Personal reflections on the novel.
      </p>
      <details class="book-review">
        <summary>
          <i class="fa-solid fa-book-open"></i>
          Read My Reflections
        </summary>
        <div class="review-content persian-text"
             lang="fa" dir="rtl">
          <h4>معرفی کتاب</h4>
          <p>
            - بدون شک یکی از شاهکارهای ادبیات جهان. روی جلد نسخه ی ترجمه شده ی این کتاب با ترجمه ی بهمن فرزانه یک جمله نوشته شده راجع به این کتاب از ناتالیا گینزبورگ نویسنده ی ایتالیایی. ((اگر حقیقت داشته باشد که می گویند رمان مرده است یا در احتضار است، پس همگی از جای برخیزیم و به این آخرین رمان سلام بگوییم.)) بنظرم خیلی جمله ی درستیه در توصیف این رمان. 
 </p>
  
             <p>
           - مارکز توی این کتاب رئالیسم جادویی معروف خودش رو به اوج می رسونه. این کتاب داستان زندگی ۶ نسل از اعضای خانواده بوئندیا در یک مکان خیالی به نام ماکوندا است. شروع این کتاب با هجرت خوزه آرکادیو بوئندیا و همسرش اورسولا به همراه گروهی از دوستانشون از زادگاهشون ریوچاست به دلیل قتلی که خوزه آرکادیو بوئندیا مرتکب شده بود و علت این قتل هم این بوده که خوزه آرکادیو بوئندیا و اورسولا به دلیل ازدواج فامیلی که انجام دادن این گروه مهاجر با رهبری خوزه آرکادیو بوئندیا به مکانی برسن در کنار یک رودخانه.  خوزه آرکادیو بوئندیا تصمیم میگیره که اینجا متوقف بشن و شهری به نام ماکوندا رو شکل بدن. این شروع این داستان بود و این کتاب روایت میکنه ۱۰۰ سال تاریخ ماکوندا و ۶ نسل خاندان بوئندیا که در این ۱۰۰ سال اینجا زندگی می کنن و در این ۱۰۰ سال ما شاهد رشد و توسعه ی ماکوندا یا ورود کولی ها، فناوری های مختلف، مهاجران خارجی و غیره هستیم.
</p>
<p>
- مارکز در این ۱۰۰ سال نه فقط داستان زندگی اعضای این خانواده بلکه نظرات فلسفی، اجتماعی، و حتی سیاسی خودش رو بیان میکنه. عنوان این کتاب هم خیلی جالبه ۱۰۰ سال تنهایی! نام این کتاب در زبان اصلی خودش که زبان اسپانیایی است Cien años de soledad و به انگلیسی ترجمه شده One hundred years of solitude. کلمه ی soledad یا به انگلیسی solitude به فارسی تنهایی ترجمه میشه. در زبان انگلیسی، کلمه ی loneliness هم به فارسی ترجمه میشه تنهایی ولی این دوکلمه ی بار معنایی متفاوتی دارند. loneliness یک بار معنایی منفی داره و به معنی تنهایی است که به زور به انسان تحمیل می کنن و دارای غم و اندوهه در این تنهایی. ولی کلمه ی soledad به معنای یک تنهایی انتخابیه، یک تنهایی گزینشی و یک جور خلوت درونی. وقتی به شخصیت های این کتاب نگاه می کنید نه فقط اعضای خاندان بوئندیا همه ی شخصیت هایی که در کتاب وجود دارند، آدم های تنهایی هستند. تنها به مفهموم soledad!

این کتاب اوج رئالیسم جادویی مارکز است و پر از اتفاقات بسیار عجیب از مرگ های غیر معمول, زندگی های جادویی و حتی شرایط جوی عجیب و غریب مثلا در یکی از بخش های کتاب در ماکندها باران شروع میکند به باریدن و چندین سال این بارندگی ادامه پیدا میکنم. یک نکته که راجع به خاندان بوئندیا وجود دارد اسامی عجیب و غریب آنها است. تمام پسرهای این خاندان نام هایشان یا خوزه آرکآدیو است یا آئرولیانو یا نام های دیگری که از این دوتا نام مشتق گرفته شده اند. نکته عجیبش اینه که پسرهایی که اسماشون خوزه آرکآدیو هست همه شان ویژگی های شخصیتی مشابه دارند و همینطور پسرهایی که اسماشون آئرولیانو است ویژگی های شخصیتی مشترک دارند. انگار ما شاهد یک چرخه انسانی هستیم که آدمهایی می آیند و می روند و متاسفانه هیچ کدام از اشتباهات خودشون و گذشتگان شان درس نمیگیرند و علیرغم اینکه فناوری، ارتباطات، و به طور کلی دنیا در ماکوندا تغییر میکنه، انگار این انسان هیچ وقت درس نمیگیره و مارکز یک جورهایی داره انسان رو روایت می کنه با همه نیکی ها و بدی هایش.
          </p>
        
        </div>
      </details>
    </div>
  </article>




  <!-- Add more books here -->

  <p style="font-size: 13px; color: #bcbcbc;
            text-align: center; margin-top: 40px;">

    All reviews and interpretations presented here
    reflect my personal views.
  </p>
</div>







    

    <hr class="section-divider">
    
    <!-- بخش تماس در انتهای صفحه ثابت می‌ماند -->
    


<div class="contact-section">
  <h3>Contact Information</h3>

  <p>
    <a href="mailto:ashkan.amirnia@polymtl.ca">
      <i class="fa-solid fa-envelope"></i>
      ashkan.amirnia@polymtl.ca
    </a>
  </p>

  <div class="social-links">
    <a href="https://www.linkedin.com/in/ashkan-amirnia"
       target="_blank" rel="noopener noreferrer">
      <i class="fa-brands fa-linkedin"></i>
      LinkedIn
    </a>

    <a href="https://scholar.google.com/citations?user=ERXe3A0AAAAJ&amp;hl=en"
       target="_blank" rel="noopener noreferrer">
      <i class="fa-solid fa-graduation-cap"></i>
      Google Scholar
    </a>
  </div>
</div>
</div> <!-- End of main container -->



  <!-- اسکریپت کوتاه جاوااسکریپت برای جابجایی بین تب‌ها -->
  <script>
    function openTab(evt, tabName) {
      // مخفی کردن تمام محتواها
      var i, tabcontent, tabbuttons;
      tabcontent = document.getElementsByClassName("tab-content");
      for (i = 0; i < tabcontent.length; i++) {
        tabcontent[i].className = tabcontent[i].className.replace(" active", "");
      }

      // غیرفعال کردن استایل تمام دکمه‌ها
      tabbuttons = document.getElementsByClassName("tab-button");
      for (i = 0; i < tabbuttons.length; i++) {
        tabbuttons[i].className = tabbuttons[i].className.replace(" active", "");
      }

      // نشان دادن محتوای تب کلیک شده و فعال کردن دکمه آن
      document.getElementById(tabName).className += " active";
      evt.currentTarget.className += " active";
    }
  </script>
</body>
</html>
