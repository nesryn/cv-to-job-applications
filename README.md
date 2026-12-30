# CV to job applications

A skill for Claude. Give it a CV and it finds matching jobs, writes a tailored CV and cover letter for each one, and sends the applications after you approve them.

It works for any profession, country and language.

## What it does

1. Reads the CV and asks a few short questions, once, then reuses the answers
2. Chooses countries from the languages on the CV
3. Finds jobs, companies, startups and freelance missions, checks they are still open, and sorts them by how to apply: email, web form, or by the applicant only
4. Tailors the CV and letter for each one, without inventing anything, and tests that recruitment software (ATS) can read the CV
5. Shows you the list and waits for your approval
6. Sends the emails from your own mailbox and keeps a tracker
7. Fills in web forms through Claude in Chrome when it is connected, or gives you one page with links, files and ready-to-paste answers
8. Can search again every weekday, and always stops for your approval

## Install

**In Claude Code**, for all your projects:

```bash
git clone https://github.com/nesryn/cv-to-job-applications.git
mkdir -p ~/.claude/skills
cp -r cv-to-job-applications/cv-to-job-applications ~/.claude/skills/
```

**In the Claude app:** download this repository, zip the inner `cv-to-job-applications` folder (the one that contains `SKILL.md`), and upload the zip as a skill in your Claude settings.

## Use

Attach your CV and write:

> Find jobs that match my CV and prepare the applications.

To send emails, connect your own mailbox to Claude. Without one, you get the texts and files ready to send yourself.

To have web forms filled in and files attached, install and connect Claude in Chrome.

## Limits

- Some websites need you to sign in, solve a CAPTCHA or accept terms yourself. Without Claude in Chrome, you may also need to upload the CV yourself.
- An application counts as sent only when the website or mailbox confirms it.
- Applying for someone else needs that person's agreement first.
- The fit score is an estimate, not a chance of getting an interview.
- The ATS check is a good test, not a guarantee, because each employer's software works differently.

## Privacy

Never add real CVs, letters, applicant profiles or trackers to this repository.
