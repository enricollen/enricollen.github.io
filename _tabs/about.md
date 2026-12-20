---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
description: >-
  Enrico Nello — AI Engineer based in Pisa, Italy. MSc in Artificial Intelligence
  and Data Engineering (University of Pisa). Working on AI agents, LLMs, computer
  vision and information retrieval.
---

<!-- > Add Markdown syntax content to file `_tabs/about.md`{: .filepath } and it will show up on this page.
 {: .prompt-tip }-->

<style>
a.img-link:has(> img[src$="avatar.jpg"])::before { display: none; }
</style>
<img src="../assets/img/avatar.jpg" alt="Enrico Nello presenting the AI-Augmented Delphi poster at the Spoke 9 congress" width="200" height="240" loading="eager" decoding="async">

Hello there! I'm Enrico Nello, a Computer Engineer with MSc degree in Artificial Intelligence & Data Engineering. I've had a passion for computing since my youth, which has shaped my academic paths until now. When I'm not geeking out 💻, I'm really into wildlife photography (check out some of my shots <a href="https://www.juzaphoto.com/me.php?l=it&p=224911" target="_blank" rel="noopener noreferrer">here</a>)📸 and surfing 🏄‍♂️, hobbies that refresh my mind and enhance my creativity.

Feel free to check out my <a href="https://github.com/enricollen" target="_blank" rel="noopener noreferrer">GitHub profile</a> for more detailed insights into my coding activities and repositories.

## 🎓 Academic Background

**Master’s Degree:** Artificial Intelligence and Data Engineering  
**University:** University of Pisa, 2021-2024  

**Bachelor’s Degree:** Computer Engineering  
**University:** University of Pisa, 2017-2021  

## 💼 Work Experience
**Role**: AI Tech Lead (since October 2026) — previously AI Engineer (January 2026 – October 2026)   
**Company**: <a href="https://extrared.it/" target="_blank" rel="noopener noreferrer">ExtraRed</a> <a href="https://www.eng.it/" target="_blank" rel="noopener noreferrer">(Engineering)</a>   
**Location**: Pisa  
**Duration**: January 2026 – Present

**Role**: AI Engineer   
**Company**: <a href="https://helaglobe.com/" target="_blank" rel="noopener noreferrer">Helaglobe</a>    
**Location**: Florence  
**Duration**: September 2024 – December 2025

## 📄 CV

My CV is available on request. Click the button below, leave your details and I'll send it to you by email.

<details id="cv-request">
<summary class="btn btn-primary mb-3">Request CV</summary>
<form action="https://api.web3forms.com/submit" method="POST" id="cv-request-form">
  <input type="hidden" name="access_key" value="9804d8b9-18c9-4b74-87b8-5be6475aa2d6">
  <input type="hidden" name="subject" value="CV request from enricollen.github.io">
  <input type="hidden" name="from_name" value="Website CV request">
  <input type="checkbox" name="botcheck" style="display: none;" tabindex="-1" autocomplete="off">
  <div class="mb-3"><input class="form-control" type="text" name="name" placeholder="Name" required></div>
  <div class="mb-3"><input class="form-control" type="email" name="email" placeholder="Email" required></div>
  <div class="mb-3"><input class="form-control" type="text" name="company" placeholder="Company / Organization" required></div>
  <div class="mb-3"><textarea class="form-control" name="message" rows="3" placeholder="Message (optional)"></textarea></div>
  <button type="submit" class="btn btn-primary">Send request</button>
</form>
<p id="cv-request-status" class="mt-3" role="status" hidden></p>
</details>
<script>
document.getElementById('cv-request-form').addEventListener('submit', function (e) {
  e.preventDefault();
  var form = e.target;
  var button = form.querySelector('button[type="submit"]');
  var status = document.getElementById('cv-request-status');
  button.disabled = true;
  status.hidden = true;
  fetch(form.action, {
    method: 'POST',
    headers: { 'Accept': 'application/json' },
    body: new FormData(form)
  })
    .then(function (r) { return r.json(); })
    .then(function (data) {
      if (data.success) {
        form.hidden = true;
        status.textContent = '✅ Thanks! Your request has been sent, I will get back to you by email soon.';
      } else {
        button.disabled = false;
        status.textContent = '❌ Something went wrong. Please try again or email me directly.';
      }
      status.hidden = false;
    })
    .catch(function () {
      button.disabled = false;
      status.textContent = '❌ Something went wrong. Please try again or email me directly.';
      status.hidden = false;
    });
});
</script>

## 📬 Contact Information

If you need to reach out to me, feel free to email me at:
- 📧 nello.enrico@gmail.com

Thank you for visiting my page!