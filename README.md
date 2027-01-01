# Barbering Booking Platform

A full-stack barbering booking platform serving 300+ clients. The public site is a Next.js app. Booking requests go to an API on AWS: API Gateway in front of Python Lambdas, which save each one to DynamoDB, block duplicates, and email both the client and me. Moving off a server that went to sleep cut the first booking after idle from 51 seconds to 2.2.

**Live site:** [henryhaistudio.com](https://henryhaistudio.com)

![Landing page with the triptych hero and navigation](screenshots/01-hero.jpg)
![About section listing years cutting, locations and photography](screenshots/02-about.jpg)
![Services and pricing list](screenshots/03-services.jpg)
![Tabbed gallery of haircut work](screenshots/04-gallery.jpg)
![Locations section with the Milpitas and Irvine shops](screenshots/05-locations.jpg)
![Appointment request form with three preferred slots](screenshots/06-booking-form.jpg)
![Booking policies, submit and footer](screenshots/07-booking-form-footer.jpg)
![Confirmation shown after a booking is accepted](screenshots/08-confirmation.jpg)

### On a phone

The hero is a triptych on desktop and a single frame on mobile, rather than the same three photographs shrunk to fit. Navigation collapses into a full-screen menu carrying the same numbered index as the desktop sidebar.

<p>
  <img src="screenshots/09-mobile-hero.jpg" alt="Hero on a phone, a single frame rather than the desktop triptych" width="46%">
  <img src="screenshots/10-mobile-menu.jpg" alt="Full-screen navigation menu on a phone" width="46%">
</p>

## Appointments dashboard

A private React dashboard lists booking requests from DynamoDB, with headline stats and a card per request. It holds client names, phone numbers and email addresses, so it sits behind a sign-in. *(Contact details redacted below.)*

![Appointments dashboard](screenshots/dashboard.png)

## Architecture

```
Browser  -->  Next.js site (web/) on Vercel
                    |
                    v
              POST /booking  -->  API Gateway  -->  booking Lambda (Python)
                                                        |
                                                        +--> DynamoDB, one item per booking
                                                        +--> Resend, confirmation to the client
                                                        +--> Resend, notification to the owner

Browser  -->  Dashboard (client/) on S3 and CloudFront
                    |
                    v
              GET /appointments  -->  API Gateway  -->  dashboard Lambda  -->  DynamoDB
```

The AWS side is one SAM template with a stack per stage, test and prod. [`infra/README.md`](infra/README.md) has the service list, the deploy steps and the rollback.

## Why it moved to AWS

The first API was Express on Render's free tier, which sleeps after fifteen idle minutes. On October 22, 2026 the first request after that took 51.3 seconds. The form sat on "Sending..." while the booking went through behind it.

| | Express on Render | Lambda on AWS |
|---|---|---|
| First booking after 15 idle minutes | 51.3 s | 2.2 s |
| Booking record | Google Sheet | DynamoDB |
| Duplicate check | in memory, one process | DynamoDB conditional write |
| Rate limit | in memory | DynamoDB counter per window |
| Secrets | host environment variables | Parameter Store |

## How a booking works

1. The form posts JSON to `POST /booking` and gives up after 15 seconds with a retry message.
2. The Lambda checks a hidden bot field and the rate limit, then validates every field again.
3. A conditional write to DynamoDB rejects the same booking sent twice, even when two taps land on two instances.
4. The booking is saved, both emails go out, and then the Lambda answers. It waits for the emails because Lambda freezes once it responds.

**Saved means success.** If the booking is saved but an email fails, the client still sees a confirmation, because an error would only make them submit it again. The form shows an error only when the booking reached neither the table nor my inbox.

Every booking is a request. I confirm each one myself.

## Security

- Each Lambda's role names only the tables and parameters it uses, with no wildcards. A test reads the template to keep it that way.
- No secret is in the repo, the template or the browser bundle.
- The storage buckets are private and only reachable through CloudFront.

## The Express version

The original API is still in `server/`, with its tests, as the fallback. It writes to the Google Sheet that held every booking before the move.

It also has an MCP server with two tools, `check_availability` and `request_booking`. That runs locally over stdio, isn't hosted, and uses the Google Sheet, so bookings made on the website since the move don't show up in it.

## Tests

```bash
npm test                          # web and server
npm run test:e2e                  # Playwright booking path
cd infra && uv run pytest         # AWS
```

131 pytest tests cover the AWS side against mocked AWS, with tables created from the real template. There are 41 web tests, 145 server tests and 8 Playwright tests. None of them reach AWS, Google or an email provider.

## Run it locally

```bash
cd web
npm install
cp .env.example .env.local        # points the form at an API
npm run dev
```

Then open `http://localhost:3000`. To run your own API, follow [`infra/README.md`](infra/README.md), then set `NEXT_PUBLIC_API_BASE_URL` to its address. That value is read at build time, so changing it needs a new build.

## What's in the repo

| Folder | What it is |
|---|---|
| `web/` | The public site. Next.js, TypeScript, Tailwind |
| `infra/` | The AWS API. Python Lambdas, the SAM template, deploy scripts |
| `client/` | The appointments dashboard. React, Material UI |
| `server/` | The original Express API and the MCP server |
| `screenshots/` | The pictures on this page |
