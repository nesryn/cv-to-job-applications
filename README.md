# CV to job applications

A skill for Claude. Give it a CV and it finds matching jobs, writes a tailored CV and cover letter for each one, and sends the applications after you approve them.

It works for any profession, country and language.

## What it does

1. Reads the CV and asks five short questions
2. Chooses countries from the languages on the CV
3. Finds jobs, companies, startups and freelance missions, and checks they are still open
4. Tailors the CV and letter for each one, without inventing anything
5. Shows you the list and waits for your approval
6. Sends the emails from your own mailbox and keeps a tracker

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

## Limits

- Some websites need you to upload the CV, sign in or accept terms yourself.
- The fit score is an estimate, not a chance of getting an interview.

## Privacy

Never add real CVs, letters or trackers to this repository.
