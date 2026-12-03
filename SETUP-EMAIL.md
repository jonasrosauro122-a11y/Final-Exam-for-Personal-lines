# Personal Lines Exam: Result Form Email

When a VA submits, the LAVA Examination Result Form is emailed through EmailJS.
EmailJS settings for this exam: Public Key 8S8fdMqY1FPMx_IyX, Service service_bkmrpi9, Template template_4bioe7n.
In EmailJS, template_4bioe7n must contain the code from EMAILJS-TEMPLATE.html (Code Editor),
Subject {{subject}}, and the four recipients in To Email.
The form's title says "Insurance Personal Lines Final Exam" automatically.

- Score is out of 90: 70 dropdown questions + 20 drag-and-drop items.
- Wrong drag-and-drop items are listed as D1-D20 with the VA's choice and the correct policy.
- Both exams share EmailJS's free 200 emails per month.
- Every result is also saved in Netlify -> Forms (exam-results).

Pass / Try Again pictures: images/passed.svg and images/try-again.svg
(change RESULT_IMAGES near the top of the script in index.html to use your own photos).
