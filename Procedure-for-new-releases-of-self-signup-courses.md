The latest release of the intro-ns course should always have course_id=2

Whenever a new release is to be rolled out do the following:

0) make a backup mbz of the intro-ns-devel call it intro-ns_release.mbz
1) make a backup mbz of current intro-ns course including users, grades etc
2) make a new course and retore the course contents with users etc into this course. Rename this course intro-ns legacy
3) remove all content form course with id=2, BUT NOT THE USERS
4) restore the newest release of intro-ns (intro-ns_release.mbz) into the course with id=2
5) Edit course settings to show one topic per page

