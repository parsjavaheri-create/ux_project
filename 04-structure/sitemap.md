# Information architecture

Navigation pattern: tab bar, because users need fast, one-thumb switching between three core areas—Friends, Home (swiping), and Likes/Dislikes—without getting lost in nested menus.
| # | Screen | Content and actions on it |
|---|---|---|
| 01 | Welcome / Start | Popcorn logo and a single "Start session" button to jump straight into swiping without a long signup quiz. |
| 02 | Home (Swipe Deck) | Movie poster, title, genre, runtime, short description, tap-to-play "Watch trailer" button, and swipe right/heart (like) or swipe left/thumbs down. |
| 03 | Trailer Player | Plays the movie trailer on demand when tapped (no autoplay), with a close button to return directly to the card. |
| 04 | Friends (Group Session) | Add or invite up to 3 friends (4 people max) into a shared session and see when everyone has finished swiping. |
| 05 | Likes & Dislikes | Opened from the right-hand menu icon; lets the user switch between their Liked and Disliked lists to review past swipes or change a vote. |
| 06 | Group's Top Pick | Appears once the group finishes a round, highlighting the movie most friends liked so they know what to watch. |

User flow of the main journey: img/user-flow.png
States designed: loading (02 fetching cards, 06 calculating group match) · empty (04 no friends added yet, 05 no likes/dislikes yet) · error (03 trailer unavailable, 04 friend disconnected) · success (06 group's top-liked movie found)
Wireframes (Figma page 03 Wireframes): img/wireframes.png