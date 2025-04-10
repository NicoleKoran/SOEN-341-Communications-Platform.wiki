
# Sprint 4 – Meeting Minutes

**Sprint Duration:** March 21 to April 11  
**Team:** Robert, Tala, Noah, Nicole, Justin, Abdul, Andrii

## What we did

- Finished all core features: login, register, direct + group chats, messaging (text + image), admin features (promote users, delete messages/chats).
- Added extra features like:
  - Profile picture upload/reset
  - Reply-to-message support
  - Admin-only group chat creation
- All features work well in our local environment.
- Final presentation prep: demo works, UML diagram, architecture diagrams (vertical, horizontal, layered), final README.

## Planning & coordination

- 3 meetings this sprint to assign work, test features, and finalize presentation.
- Issues labeled on GitHub with priority, risk, and story points.
- Main focus this sprint was bug fixes, testing, and cleaning up the UI.

## Meeting logs

**March 22**  
- Task: Fix reply-to-message feature and test image upload  
- Justin worked on replies, Noah on image testing  
- Replied messages weren't showing up correctly → fixed parsing of `replyTo`  
- Image preview also fixed when uploading from chat

**March 31**  
- Task: Full user flow testing + polish mobile layout  
- Everyone tested a few features  
- Found/resolved mobile chat list resizing issue  
- All test cases passed

**April 9**  
- Task: Final run-through of everything + presentation prep  
- Nicole updated UML, Robert cleaned up architecture diagram  
- Abdul and Tala handled slides + demo  
- Practiced demo and walkthrough, everything works  
- Meeting with TA confirmed

## Code and structure

- Frontend files separated: login.html, index.html, styles.css, login.js, script.js
- Backend in server.js, routes grouped by purpose (users, chats, messages)
- Used camelCase for variables/functions
- Followed Google JavaScript Style Guide: https://google.github.io/styleguide/jsguide.html

## GitHub

- Commits are clear and linked to issues
- Pull requests were reviewed by someone on the team
- GitHub Projects used to track what’s done and what’s left

## Testing

- No CI pipeline, but manually tested everything
- Over 10 acceptance tests done:
  - login with valid/invalid info  
  - creating chats  
  - sending messages  
  - uploading images  
  - replying  
  - admin deleting chats  
  - promoting users
- We checked UI behavior and confirmed .json files were updating correctly


