# Jitangaze App

A platform professionals get to showcase their portfolios and resumes

Where professionals meet their clients

Where recruiters/companies meet their future employees

How it'll work?

@ first time user visits the app, will land onto a nice page which will showcase some good stuffs about the app and some testimonial and why they should sign up, they can opt not to sign up but can still search and see some portfolios

Landing page also will show some most searched jobs and portfolios(maybe) but job mostly

If they sign up/login they will be redirected to their dashboards with some basic information

Registered user can create a company account which will eventually add him/her super admin of the company... Later they can add more users to become admins of the company. Admins of Jitangaze will be able to verify users and company.

Authenticated users will see landing page differently(as home page) where everything they will see about jobs or related portfolios relates to them.

@In the dashboard, users will be able to create, add, or edit their profiles, resumes amd projects collections. 

There will be several pages in dashboard for indivuals i.e.

-> Home where some related stuffs about the user will be shows e.g jobs, portfolios, statistics and some basic info about user

-> Profile where user will be able to add, edit or delete their profile information that includes but not limited basic information (profile image, cover photo, title/profession, bio, location and about), contact info(websites, social media and phone number), hobbies...
... and services.

-> Resume where user will be able to add, edit or delete their resume which includes uploadind CV, add education background, experience and skills.

-> Projects collections where user will be able to create, edit or delete a collection, add images, videos, audios or pdfs in each collection.

-> Jobs where all jobs that relates to the user, jons he applied or he posted will display.

-> Setting where user will be able to choose suitable template which his/her portfolio will look like when any person visits it. Also choose fonts etc. They will also be able to edit their basic infos like username, name, rmails and passwords.

-> Notifications where all notifications will display, about job alerts, new connections, new follow etc.

-> Messages where all private messages will display.

For registered companies, there will be an option to add admins... Also they can find clients who hires companies for some designated works... But everything else will be just like an individual dashboard.
...
@another interesting part will be jobs where in this page there will be two routes, post a job and view available jobs posts

-> Registered companies will be able to post jobs and verified companies will have their jobs automatically verified while unverified companies will have to wait for their jobs to get verified to be publicly available.

-> Other users will be able to post jobs/business in the normal social media section where different discussions, posts, etc will be available.

@ User/company portfolio pages will consists of four pages 
-> About ( title, location, bio, services, hobbies etc)
-> Resume ( CV, education, experience and skills)
-> Portfolio (project collections)
-> Contact ( direct messages, social media links, location, address)

@ Search portfolio page where user can search for only portfolios to help easy search, registered user will choose keywords related to their professions in dashboard/profile page.

@ One cool stuff about this idea is that every registered user/company will be able to choose their suitable templates, this will make it more relatable since its portgolio site and there are different professions, musician can't have the same template as the math professor 😉.

@ Another feature which most social networks have is connections and follow, every user will be able to add connections which will help reach many people and get jobs easily whether as a freelancer or full time employee... There will be an option to choose whther user wants freelance or full time jobs.
...
Routes

/ home/landing page for both authenticated and unauthenticated users.

/login

/signup

/dashboard
-> /dashboard/home
-> /dashboard/profile
-> /dashboard/resume
-> /dashboard/projects-collection
-> /dashboard/jobs
-> /chats
-> /chats/?chat=${chat_id}
-> /dashboard/notifications
-> /dashboard/settings

/p Portfolios page for serching etc
/p/:username individual/company portfolio site

/jobs
/jobs/post-a-job
/jobs/view-jobs
jobs/view-jobs/?job=job-name-${job_id}

/templates displays all templates for all users whether authenticated or not with two categories for individuals and for companies ie construction company 
/template/:template-name
