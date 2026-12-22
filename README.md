# Newsloom

A personal English-language news desk for AI, technology, study abroad, sports, World, nonpolitical Bangladesh news, Bangladesh campus competitions, and Electrical and Electronic Engineering. Newsloom fetches RSS feeds and official YouTube feeds on the server, sorts stories newest first, and refreshes every two minutes while its page is open.

## Run locally

Requires Node.js 22.12 or newer.

```bash
npm install
npm run dev
```

Netlify Dev serves the site and both API functions locally. Open the URL it prints. The first run may install the Netlify CLI through `npx`.

## Deploy

Deploy the `nightwire` directory with Netlify CLI or connect it as a Netlify project. The included `netlify.toml` publishes `public` and routes `/api/news` and `/api/article` to Netlify Functions. `/api/news` can be cached for up to 60 seconds, expiring at midnight if sooner.

## Sources

To fetch Facebook posts directly, set `FACEBOOK_ACCESS_TOKEN` as a server-only environment variable for Netlify Functions (or in your local Netlify Dev environment). The token and its Meta app must be authorized to read the 11 configured Pages through the Graph API `/posts` endpoint. For Pages you don't manage, check whether your app has Meta's approved Page Public Content Access. Public Page URLs alone do not grant API access. Without working authorization, Nightwire keeps using the existing publisher and indexed sources where available.

Authorized Facebook posts with captions are checked on the same two-minute refresh as the rest of the desk. They appear under the existing topics with a link to the original post and follow the desk's language and Bangladesh coverage filters and midnight reset.

Nightwire uses publisher RSS where available and Google News RSS for AP News, Reuters, Jamuna News, Dhaka Post, Rumor Scanner Bangladesh, The Dissent, and several of the requested sources. InfoGram Bangladesh uses its publisher RSS and BDCricTime uses its publisher news sitemap. Other requested sources use Google News results for their public Facebook pages or publisher websites; this only covers posts and articles that Google News indexes. Broader Google News queries cover Bangladeshi students abroad, university competitions, and Bangladesh EEE, with credits taken from each result's publisher. The other configured feeds include BBC, The Guardian, Al Jazeera English, DW, France 24, TechCrunch, The Verge, MIT Technology Review, Ars Technica, The PIE News, Study International, ESPNcricinfo, The Daily Star, The Business Standard and its Infograph section, Dismislab, IEEE Spectrum, EE Times, Electronic Design, and Electronics Weekly. TechCrunch and Electronic Design also have Google News fallbacks. Feed availability varies; a configured source may not have eligible stories in every refresh. The footer links to the InfoGram Bangladesh publisher site.

The reader starts with publisher feed paragraphs or an excerpt. When there are no feed paragraphs, it attempts to extract readable text from approved HTTPS publishers, checking every redirect. Google News links, blocked pages, and headlines with no accessible body retain the available feed text and a linked credit. Matching coverage from other publishers appears when available, and missing or broken images fall back to a monochrome illustration.

The YouTube button beside World opens a searchable view of recent uploads from the configured news and creator channels. The reader can show matching official uploads from BBC News, DW News, Reuters, and Al Jazeera English. Demand shows one recent upload per available creator: Khalid Farhan, Trinomial Podcast, Sadman Sadik, Ayman Sadik, Munzereen Shahid, Khadizatul Kobra Sonya, Enayet Chowdhury, Greg Mat, and IELTS Advantage.

The recent-news slideshow advances every five seconds and includes previous, next, and pause controls. Automatic news and video refresh runs every two minutes while the page is open; the Refresh button requests updates immediately. At midnight Bangladesh time (UTC+6), the desk clears the previous day's stories. Only stories published on the current Bangladesh calendar date appear.
