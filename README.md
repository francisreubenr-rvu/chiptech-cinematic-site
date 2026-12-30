<p align="center">
  <a href="https://chiptech-rvu.vercel.app"><img src="docs/images/banner.webp" alt="ChipTech, RV University. Make something that works. A glowing circuit board floats beside the title." width="100%"></a>
</p>

This is the website of ChipTech, RV University's student electronics and hardware club. It tells you what the club does, what's coming up, who runs it and how to join.

**[Visit the site](https://chiptech-rvu.vercel.app)**

## What's on it

| Page | What you'll find |
|---|---|
| **Home** | Who the club is, a circuit board you can switch on, and how to join |
| **Events** | What's coming up, with the full [Ideathon 4.0 programme](https://chiptech-rvu.vercel.app/events/ideathon-4) |
| **People** | The core team, as the club announced it |
| **Projects** | A soldering clip, an LED current calculator and a complete series circuit |
| **Blogs** | A reading room, ready for the club's first articles |
| **News, photos, vlogs, awards, leaderboards** | A page each. Anything not published yet says so |

## Run it

You need Node.js 24 and pnpm.

```bash
git clone https://github.com/francisreubenr-rvu/chiptech-cinematic-site.git
cd chiptech-cinematic-site
pnpm install --frozen-lockfile
pnpm dev --port 3077
```

Open `http://localhost:3077`. Use `pnpm check` for types and `pnpm build` for a production build.

## Put it online

The Vercel project is called `chiptech`. It isn't connected to GitHub, so a push doesn't change the live site. Deploy by hand:

```bash
vercel link --project chiptech
vercel deploy          # a preview to check
vercel deploy --prod   # the live site
```

After a deploy, open a few pages directly, play the media, and look at it on a phone.

## Files

```text
client/src/pages/        one file per page
client/src/components/   layout, media, animation and the circuit board
client/src/lib/          club details and media records
client/src/signal.css    the current look
client/public/           pictures and video
server/                  an optional Express server, not used on Vercel
docs/                    source notes, planning history and pictures
DESIGN.md                design direction and accessibility choices
```

Built with React, TypeScript, Vite, Wouter and Tailwind CSS. Animations can be paused and follow your reduced-motion setting.

## Credits

- Names, roles, taglines and announcement slides come from [ChipTech's Instagram](https://www.instagram.com/chiptech_rvu/). They are a dated selection, not a live feed.
- Ideathon 3.0 photos come from the club's album. The Ideathon 4.0 poster is shown as the college made it.
- Event details are summarised from the [Unstop listing](https://unstop.com/competitions/ideathon-40-rv-university-bangalore-1750113). Where it and the poster differ, the page says so.
- The soldering clip is by Circuitmix and links to the original. The fox in the reading room is AI-generated and labelled as fiction.

[docs/LIVE-SITE.md](docs/LIVE-SITE.md) lists every source. Third-party media belongs to its owners, and using it here doesn't pass on any rights.
