CS 123: A Hands-On Introduction to Building AI-Enabled Robots
#############################################################

.. raw:: html

   <style>
     #pupper-hero { 
       position: relative; 
       max-width: 900px; 
       margin: 1rem auto;
       border-radius: 8px;
       overflow: hidden;
       box-shadow: 0 4px 12px rgba(0,0,0,0.1);
       /* Fixed aspect ratio based on image */
       aspect-ratio: 16/9;
     }
     #pupper-hero img, #pupper-hero video { 
       position: absolute;
       top: 0;
       left: 0;
       width: 100%; 
       height: 100%;
       object-fit: cover;
       object-position: center;
       display: block;
       transition: opacity 0.5s ease-in-out;
     }
     #pupper-hero video {
       display: block !important;
       opacity: 0;
     }
     #pupper-hero video.showing {
       opacity: 1;
     }
     #pupper-hero img.showing {
       opacity: 1;
     }
     #pupper-hero img:not(.showing) {
       opacity: 0;
     }
   </style>

   <div id="pupper-hero" aria-label="Pupper hero">
     <img id="pupper-photo" class="showing" src="_static/pupper_splash.jpg" alt="Pupper cover">
     <video id="pupper-video" muted playsinline preload="auto" aria-label="Pupper demo (muted)">
       <!-- webm first, mp4 fallback for Safari/iOS -->
       <source src="_static/pupper_demo.webm" type="video/webm">
       <source src="_static/pupper_demo.mp4" type="video/mp4">
       Your browser does not support HTML5 video.
     </video>
   </div>

   <div style="text-align: center; margin: 0.5rem 0; font-style: italic; color: #666;">
     Pupper Robot
   </div>

   <script>
   (function () {
     const photo = document.getElementById('pupper-photo');
     const video = document.getElementById('pupper-video');

     const SEG_LEN = 5;               // seconds of video per cycle
     const PHOTO_MS = 5000;           // 5s photo
     let segIndex = 0;

           function showPhoto() {
        photo.classList.add('showing');
        video.classList.remove('showing');
        video.pause();
        setTimeout(showVideoSegment, PHOTO_MS);
      }

           function showVideoSegment() {
        photo.classList.remove('showing');
        video.classList.add('showing');
        video.muted = true; // required for autoplay on most browsers
        const start = segIndex * SEG_LEN;

       const playSegment = () => {
         const end = start + SEG_LEN;

         // Seek to start of this segment if needed
         if (video.currentTime < start || video.currentTime >= end) {
           video.currentTime = start;
         }

         const onTime = () => {
           if (video.currentTime >= end) {
             video.removeEventListener('timeupdate', onTime);
             video.pause();
             // Advance to next segment (wrap around at video duration)
             const segCount = Math.max(1, Math.floor(video.duration / SEG_LEN));
             segIndex = (segIndex + 1) % segCount;
             showPhoto();
           }
         };
         video.addEventListener('timeupdate', onTime);
                             video.play().catch((error) => {
            console.log('Autoplay blocked:', error);
            // If autoplay is blocked, fall back to showing controls and user interaction
            video.setAttribute('controls', '');
            video.classList.add('showing');
            photo.classList.remove('showing');
          });
       };

               // Ensure we know the duration before segment math
        if (isFinite(video.duration) && video.duration > 0) {
          playSegment();
        } else {
                     const onMeta = () => { video.removeEventListener('loadedmetadata', onMeta); playSegment(); };
           video.addEventListener('loadedmetadata', onMeta);
           // Load video immediately for better Chrome Mac compatibility
           video.load();
        }
     }

           // Kick off once metadata is ready; if already loaded, start immediately
      if (isFinite(video.duration) && video.duration > 0) {
        showPhoto();
      } else {
                 video.addEventListener('loadedmetadata', showPhoto, { once: true });
         // Load video immediately for better Chrome Mac compatibility
         video.load();
      }
   })();
   </script>


.. raw:: html

   <style>
     .fp-wrap { max-width: 900px; margin: 1.5rem auto 2rem; }
     a.fp-banner { position: relative; display: block; border-radius: 10px; overflow: hidden;
       box-shadow: 0 4px 14px rgba(0,0,0,0.18); text-decoration: none; }
     a.fp-banner img { display: block; width: 100%; height: auto; transition: transform 0.35s ease; }
     a.fp-banner:hover img, a.fp-banner:focus img { transform: scale(1.03); }
     .fp-bar { position: absolute; left: 0; right: 0; bottom: 0; display: flex; align-items: center;
       justify-content: flex-start; gap: 1.5rem; padding: 2.2rem 1.1rem 0.9rem;
       background: linear-gradient(to top, rgba(0,0,0,0.85), rgba(0,0,0,0)); }
     .fp-title { color: #fff; font-size: 1.35rem; font-weight: 700; line-height: 1.2; }
     .fp-title small { display: block; font-size: 0.8rem; font-weight: 400; opacity: 0.9; }
     .fp-btn { flex: none; background: #8C1515; color: #fff; font-weight: 700; padding: 0.55rem 1rem;
       border-radius: 999px; white-space: nowrap; transition: background 0.2s ease; }
     a.fp-banner:hover .fp-btn, a.fp-banner:focus .fp-btn { background: #B1040E; }
     .fp-chips { display: flex; flex-wrap: wrap; gap: 0.45rem; justify-content: center; margin-top: 0.8rem; }
     .fp-chips a { border: 1px solid #8C1515; color: #8C1515; border-radius: 999px; padding: 0.25rem 0.75rem;
       font-size: 0.9rem; text-decoration: none; transition: background 0.2s ease, color 0.2s ease; }
     .fp-chips a:hover, .fp-chips a:focus { background: #8C1515; color: #fff; }
     @media (max-width: 600px) { .fp-title { font-size: 1.05rem; } .fp-btn { font-size: 0.85rem; padding: 0.45rem 0.8rem; } }
   </style>

   <div class="fp-wrap">
     <a class="fp-banner" href="reference/past_projects.html" aria-label="See the Fall 2026 final projects">
       <img src="_static/final_projects_fall26.jpg" alt="Fall 2026 final projects: Pupper flying, riding a skateboard, playing fetch with an arm, following hand signals, and playing soccer">
       <div class="fp-bar">
         <span class="fp-title">Fall 2026 Final Projects<small>Flying, skateboarding, fetch, soccer, and more</small></span>
         <span class="fp-btn">See all 9 projects &rarr;</span>
       </div>
     </a>
     <div class="fp-chips">
       <a href="https://adoshi25.github.io/pupster/">Pupster (flying Pupper)</a>
       <a href="https://lai-ethan.github.io/pupper-skateboard/">Pupper on a Skateboard</a>
       <a href="https://pupper-fetch.github.io/">Pupper Fetch</a>
       <a href="https://shrish.io/pupperfc/">Pupper FC</a>
       <a href="https://edhan-1.github.io/cs123_final_project/">Pupper School</a>
       <a href="https://elnukk.github.io/pupperttt/">Pupper Tic-Tac-Toe</a>
       <a href="https://yuqinvictoriama.github.io/sar-pupper/">Help Me, Pupper!</a>
       <a href="https://hideandseekpupper-cs123.vercel.app/">Hide and Seek Pupper</a>
       <a href="https://deveshaggarwal.com/pupper">Service Pupper "Leland"</a>
     </div>
   </div>

**2026-2027 Fall Teaching Team:**

* Instructors: `Jie Tan <https://www.jie-tan.net/>`_ (Google DeepMind), `Stuart Bowers <https://handsonrobotics.org/>`_ (Google DeepMind, Hands-On Robotics)
* Co-Instructor: `Prof. Karen Liu <https://tml.stanford.edu/#people>`_ (Stanford CS)
* TAs: `Ankush Dhawan <https://ankushdhawan5812.github.io>`_ (PhD, MechE), `JC Hu <https://www.linkedin.com/in/jc-hu/>`_ (coterm, CS)

**Sign-Up Form:** This course's enrollment is conducted via enrollment code. The `Student Registration Form <https://tinyurl.com/cs123-2026fall>`_ will open at 9 am on September 7th. We will select 6 people in each undergraduate year in a first-come, first-served manner.

**Overview:**

Welcome to the course page for Stanford's class on legged robots!
This course offers a hands-on introduction to AI-powered robotics. Unlike most introductory robotics courses, students will learn essential robotics concepts by constructing a quadruped robot from scratch and training it to perform real-world tasks such as navigation and command following. The course covers a broad range of topics critical to robot learning, including motor control, forward and inverse kinematics, system identification, simulation, and reinforcement learning. Through weekly labs, students will construct and program an agile robot quadruped named Pupper. In the final few weeks, students will undertake an open-ended project, such as training Pupper to perform agile movements, developing a vision system to allow Pupper to play fetch, or adapting large language models to enable Pupper's ability to communicate with humans.

*"Empowering robots with AI is essential to make them smart and useful in people's daily life. It is one of the most important research directions in both academia and industry. This class teaches the most relevant skills, gives students hands-on experiences, and prepares them for a career in the area of AI and robotics."* - Jie Tan, Director at Google DeepMind

**Time:** Monday, 3:30pm - 6:20pm

**Lecture Location:** `STLC 114 <https://maps.app.goo.gl/QGiEyTeMVugydhYE6>`_, *in-person attendance required*

**Instructor Office Hours:**
    * Jie, Stuart & Karen: Office hours by appointment. Reach out to the teaching team via email to schedule.

**TA Office Hours Location:** Gates B08

**TA Office Hours (subject to change 1st week by classroom availability):**

    * Ankush: Mondays 9:30am - 11:00am, Thursdays 9:30am - 11:00am
    * JC: Tuesdays 3:00pm - 5:00pm, Thursdays 3:00pm - 5:00pm (Gates B02), `additional hours <https://calendly.com/jchu0822/cs-123-additional-oh>`_ by appointment.

**Prerequisites:**

* CS106A (programming of all labs will be in Python)
* CS107 (familiarity with the terminal and command lines is sufficient) 
* MATH51/CME100 (basic understanding of gradients)
* No robotics experience necessary!!

**Number of credits:** 3

**Grading:** Students will work in assigned groups for all labs and the final project. All group members will receive the same score for each lab. Some labs may include individual written homework, which will be graded separately.

**Attendance:** Attendance is mandatory for all classes and counts for 3% of your grade. Missing 0-1 classes gives you full credit, missing 2 classes gives you 50%, and missing more than 2 gives you 0%. Students are expected to attend all classes in person. If you are unable to attend a class, please inform the teaching team in advance.

**Lab Policies:**

*Labs:* Labs are due before class the following week (by 3:30 PM on Mondays) unless otherwise noted. Each team has a total of 7 late days to use across all labs. Using one late day extends the deadline by 24 hours. A maximum of 3 late days may be used per lab. Labs submitted more than 72 hours after the deadline will not be accepted.

*Use of AI:* The use of AI tools and coding agents (e.g., Claude Code and Codex) is permitted in this course. However, expectations may vary by assignment. For some labs, we may discourage the use of coding agents when completing the implementation independently is an important part of the learning objective. For other labs, the optional labs, and the final project, we encourage students to make effective use of AI tools and coding agents to explore more ambitious ideas and achieve the best results they can. Assignment-specific guidance will be provided when applicable. Regardless of AI usage, students are responsible for understanding, testing, and being able to explain the code and work they submit.

*Final project:* No extensions are allowed for the final project proposal, progress report, or final demo video/presentation.

**Optional Labs:**
Three optional labs will be offered this quarter, with the first released in Week 3. These labs will be significantly more challenging and time-consuming than the regular labs. They may involve concepts way beyond the scope of this course and the given prerequisites, and are intentionally open-ended. There are no due dates for these labs—students are encouraged to work on them at their own pace and are welcome to develop them further as part of their final projects.
TAs will be available to support students working on the optional labs during their office hours.

**Quizzes** 
There will be two quizzes throughout the quarter, together accounting for 5% of the final grade. Quizzes will be completed individually, in person, and closed-book. They are intended to assess each student's understanding of the course material and concepts covered in the labs and lectures.

The quizzes are not intended to be difficult or tricky. If you work through the labs yourself and understand the concepts and implementations involved, the quizzes should be very straightforward. Quiz scores will be assigned individually rather than by group.

**Enrollment:** 24 students; 8 groups of 3 students

Schedule
==========================

.. note::

   The Fall 2026 course schedule is still in development and will be released on a weekly basis alongside Stanford's fall quarter schedule. In the meantime, please refer to the :doc:`Fall 2025 offering <../reference/fall_2025>` for a comprehensive course schedule with labs that are verified to work.

.. csv-table::
   :header: "Week", "Lecture", "Lab", "Lab Due Date", "Other"
   :widths: 15, 30, 30, 15, 20

   "Week 1: 9/22", ":doc:`../schedule/lectures/fall-26/lec-1`", ":doc:`../schedule/labs/fall-26/lab-1`", "9/30/26 (extended)", "No class 9/21 (holiday); lecture recorded"
   "Week 2: 9/28", ":doc:`../schedule/lectures/fall-26/lec-2`", ":doc:`../schedule/labs/fall-26/lab-2`", "10/5/26", ""
   "Week 3: 10/5", ":doc:`../schedule/lectures/fall-26/lec-3`", ":doc:`../schedule/labs/fall-26/lab-3`", "10/12/26", ":doc:`../schedule/labs/fall-26/opt-lab-1`"
   "Week 4: 10/12", ":doc:`../schedule/lectures/fall-26/lec-4`", ":doc:`../schedule/labs/fall-26/lab-4`", "10/19/26", ":doc:`../schedule/labs/fall-26/opt-lab-2`"
   "Week 5: 10/19", ":doc:`../schedule/lectures/fall-26/lec-5`", ":doc:`../schedule/labs/fall-26/lab-5`", "10/26/26", ""
   "Week 6: 10/26", ":doc:`../schedule/lectures/fall-26/lec-6`", ":doc:`../schedule/labs/fall-26/lab-6`", "11/9/26", ""
   "Week 7: 11/2", ":doc:`../schedule/lectures/fall-26/lec-7`", ":doc:`../schedule/labs/fall-26/final_project`", "11/6/26", ":doc:`../schedule/labs/fall-26/opt-lab-3`"

.. Schedule rows hidden for now — move them back under the csv-table above to restore.

   "Week 7: 11/2", ":doc:`../schedule/lectures/fall-26/lec-7`", ":doc:`../schedule/labs/fall-26/final_project`", "11/6/26", ":doc:`../schedule/labs/fall-26/opt-lab-3`"
   "Week 8: 11/9", ":doc:`../schedule/lectures/fall-26/lec-8`", "Final Project Checkpoint", "", ""
   "Week 9: 11/16", "Dead Week", "", "", ""
   "Thanksgiving Break: 11/23", "No class", "", "", ""
   "Week 10: 11/30", "Final Project Presentation", "", "", ""
   "Finals Week: 12/7", "Final code and video submission", "", "", ""

.. TODO(staff): the final project proposal / checkpoint / presentation due dates are
   still blank, and the teaching team, office hours, and sign-up form above are still
   the Fall 2025 ones. Lecture slide links on the fall-26 lecture pages are also still
   the Fall 2025 decks.

**References:** :doc:`../reference/references`

**Final Projects (Fall 2026 and past offerings):** :doc:`../reference/past_projects`

**Fall 2025 quarter website:** :doc:`../reference/fall_2025`

**Spring 2025 quarter website:** :doc:`../reference/spring_2025`

**Older offerings (materials only):** :doc:`../reference/past_offerings`
