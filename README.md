# PROJECT 73

A responsive, single-page countdown to three milestones ahead of the 2027 Formula 1 season. Built with Next.js, React, TypeScript and Tailwind CSS.

## Run locally

```bash
pnpm install
pnpm dev
```

Open `http://localhost:3000`. Run `pnpm typecheck` and `pnpm build` before release.

## Event dates and times

Edit `src/lib/events.ts` to update an event's ISO calendar date, IANA time zone, and configurable local time. All countdowns currently use India Standard Time (`Asia/Kolkata`, IST). Exact start times were not provided, so each currently targets `00:00` IST at the beginning of the event date. This is labeled as an estimate, not a confirmed event start. When a time is confirmed, update `localTime` and set `timeConfirmed` to `true`. The countdown calculation in `src/lib/countdown.ts` resolves the local target time to UTC and recalculates from the current system clock instead of decrementing a stored counter.

## Deploy to Vercel

1. Push this project to a Git provider or import the repository in Vercel.
2. Select the Next.js framework preset and use the default build command `pnpm build` (or `next build`).
3. Keep the detected package manager as pnpm; no environment variables are required.
4. Deploy and verify the production URL at desktop and mobile widths.

This project is prepared for Vercel; no deployment has been performed from this repository.
"# PROJECT73" 
