# Gud Job! 🎁

A tiny Christmas congratulations page. Tap the present: it shakes, the lid pops off, confetti and candy canes fly out, the Gud Job cat card springs up and two poinsettias bloom.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FAsvg18%2Fgud-job-congrats)

## Personalize it

Add these to the link:

| Param  | What it does                          | Example            |
| ------ | ------------------------------------- | ------------------ |
| `to`   | Name on the present and the headline  | `?to=Mika`         |
| `from` | Shows "From ..." and "With love, ..." | `&from=Aerron`     |
| `msg`  | Custom message under the headline     | `&msg=You did it!` |

Example: `https://your-site.vercel.app/?to=Mika&from=Aerron&msg=Passed%20the%20boards!`

Or just open the page and click **Make one for someone** to build the link.

## Files

- `index.html`: the whole page (HTML, CSS, JS, no build step)
- `gudjob.png`: the cat card
- `vercel.json`: static site config

Every push to `main` redeploys on Vercel automatically.
