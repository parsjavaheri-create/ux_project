# Step 2 · Benchmark of three competitors

Main task I tested: Connect with up to 4 friends, swipe through movie cards with optional trailer previews, and surface the group's most-liked movie recommendation.

Device and width: Google Pixel 11 Pro 412px x 919px

| | Competitor A | Competitor B | Competitor C |
|---|---|---|---|
| Name and link | [ReelMatch](https://reelmatch.app/) | [Queue](https://queue.co/) | [FlickMate](https://play.google.com/store/apps/details?id=pl.dmq.moviepicker) |
| Taps from start to goal | 6 taps (Open → Create Room → Share Invite → Filter → Swipe → View Matches) | 8 taps (Sign Up → Skip Onboarding → Friends Tab → Start Swipe Session → Invite → Swipe → Match List) | 5 taps (Open → Group Voting → QR/Code Join → Filter → Vote/Swipe) |
| Screenshots of every step | img/a-01.png ... | img/b-01.png ... | img/c-01.png ... |
| 3 things that work | 1. Trailer previews play when tapped instead of forcing long text synopses.<br>2. Works across mixed iPhone and Android friend groups.<br>3. Simple left/right card swipe gesture feels familiar and fast. | 1. Likes and dislikes build shared friend matches cleanly.<br>2. Huge movie catalog with clear poster art.<br>3. Custom lists let friends save top picks for later. | 1. After all votes finish, the app surfaces the group's most-liked movie to watch.<br>2. Fast QR/code join requires no long account setup.<br>3. Group voting mode is built specifically for multi-person sessions. |
| 3 things that fail | 1. Free plan caps users at 15 swipes a day.<br>2. Streaming service filters are locked behind a Pro paywall.<br>3. Autoplay trailers in newer updates can feel jarring in quiet rooms. | 1. Mandatory sign-up flow slows down quick group sessions.<br>2. Swiping deck recycles the same movie titles repeatedly.<br>3. Interface is crowded with tracking, ratings, and social feed clutter. | 1. Dated visual design with low-contrast cards and cramped text.<br>2. No built-in trailer player right on the voting card.<br>3. Limited filtering options before a group round starts. |
| 2 quotes from 1 or 2 star reviews | 1. "The free plan has 15 swipes a day... filtering by streaming service is a Pro feature."<br>2. "Not enough ratings yet, feels limited unless you pay to unlock swipes." | 1. "It doesn't work. There isn't much option, you can sign in using Apple ID or Snapchat... It doesn't sign in even if you sign up."<br>2. "The swiping feature to add items is great, but keeps recycling same titles." | 1. "Too many ads between rounds when trying to pick a movie with friends."<br>2. "Good idea for group voting, but the UI looks outdated and lacks trailers." |

## Patterns I will reuse
- **Static poster-first card with optional tap-to-play "Trailer" button:** Instead of noisy auto-playing videos, Popcorn displays a clean Movie Poster paired with runtime, genre, title, director, short synopsis, and a central **Trailer** button.
- **Dual gesture + button controls (Swipe Left/Dislike & Swipe Right/Like)** alongside explicit **Dislike** and **Heart** buttons so the Figma prototype works smoothly via both drag gestures and single taps.
- **Minimal 2-icon bottom navigation** separating **Home** (user profile, connected friends up to 4, favorite genres, most-voted history, and the **Explore** CTA) from the active movie swipe view without nested menus.

## Gaps nobody solves (my opportunity)
- **Ranked "Most-Liked" Winner for up to 4 Friends:** Existing Android apps either require 100% unanimous right-swipes (which stalls in groups of 3–4), cap free swipes, or dump unranked lists. Popcorn tracks up to 4 friends' private swipes to automatically surface the single **most-liked movie** (e.g., 4/4 or 3/4 votes) as the recommended watch.
- **Zero-Guilt Private Vetoes & Most-Voted History:** Unlike awkward out-loud debates or apps where swipes disappear immediately, Popcorn hides who swiped no during voting and logs top group picks under **Most voted** on the Home screen.

## AI use in this step
Gemini: Structure
