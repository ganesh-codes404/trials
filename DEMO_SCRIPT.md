# Screen recording script: Squat Check

**Audience:** the founder who set the assignment. About 15 minutes, in the format the brief asks for: 5 minutes presenting the product to a prospective customer, then 10 minutes demonstrating it and explaining how it works. A 6-minute cut is at the end.

**What the brief says decides it:** "what you shipped, what you verified, what you understood and how you responded when it failed." Evidence and honest limits count for more than polish, so don't rush scenes 7, 9, 10 and 11.

- **APP** is what you do on screen. **CUT TO CODE** means switch to that browser tab. **SAY** is what you read out. Change the words to sound like you, and only say what's true for you.
- The uploads and rule changes were rehearsed on the live site in Chromium, the browser Chrome is built on. **Scene 9 (your webcam) wasn't**, so try that one first.

---

## Before you record

**Set up the screen**
- [ ] **Install Google Chrome.** This Mac only has Safari and Firefox, and the app hasn't been tested in either.
- [ ] Open Chrome at `https://ganesh-codes404.github.io/squat-check/?delegate=CPU`. The ending keeps your numbers close to the ones in this script.
- [ ] Full screen, zoom 100 %, bookmarks bar hidden. Close mail, chat and tabs you don't need. Turn on Do Not Disturb.
- [ ] Have the videos ready in Finder:
  - `samples/common_sample.mp4`
  - `evidence/raw/yt_daDK0huWvfc_bodyweight/Deep Squat - Side View - JET Coaching.mp4`
  - `samples/hard/lowres.webm` (the difficult video)
- [ ] **Open the app in two tabs.** App A is the first tab and keeps the sample. App B is the last tab, for the other two videos. That way you never upload the sample twice.
- [ ] Don't show KT.md, AI_USAGE.md, this file, the OpenRouter page or the Cloudflare page.

**Open the code tabs, in this order, after the app's tab**

| Tab | File | Used in |
|---|---|---|
| 1 | [pipeline.ts:73-88](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/pipeline.ts#L73-L88) | Scene 5 |
| 2 | [process.ts:486-489](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/process.ts#L486-L489) | Scene 6 |
| 3 | [skill.ts:151-152](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/skill/skill.ts#L151-L152) | Scene 6 |
| 4 | [process.ts:810-813](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/process.ts#L810-L813) | Scene 7 |
| 5 | [criteria.yaml:67-74](https://github.com/ganesh-codes404/squat-check/blob/571ff71/skill/criteria.yaml#L67-L74) | Scene 8 |
| 6 | [App.tsx:165-173](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/App.tsx#L165-L173) | Scene 8 |
| 7 | [live.ts:134-138](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/live.ts#L134-L138) | Scene 9 |
| 8 | [coach.ts:139-150](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/coach/coach.ts#L139-L150) | Scene 10 |

- Use GitHub, not VS Code: VS Code's file list shows KT.md and this script.
- Each link opens with its lines highlighted. Zoom these tabs to about 150 % so the code is readable.
- Tab order: app A, code tabs 1 to 8, app B. `Cmd+1` is app A, `Cmd+2` to `Cmd+8` are code tabs 1 to 7, and `Cmd+9` is app B. Click code tab 8.

**Do one full practice run**
- [ ] Answer Chrome's questions about the camera and the local network now, so they don't pop up in the recording.
- [ ] Try scene 9 on your own webcam. Place it side-on, about hip height, with your whole body in view and room to walk in.
- [ ] Upload all three videos and compare with the table at the end. If Chrome on your Mac gives a different verdict, go by what's on screen.
- [ ] The AI coach has about 50 free requests a day. Each upload and each rule change uses at least one.

**While recording**
- The sample takes about 60 seconds to analyse. The script talks over it. If there's silence left, cut it in editing.
- Pause for a second between scenes. It makes cutting easy.

---

# Part 1: the product, as I'd present it to a customer (about 5 minutes)

## Scene 1. Opening (0:00–1:00)

**APP:** App A, home page. Don't click yet.

**SAY:**
> Hi, I'm Ganesh, and this is my submission for the squat analysis assignment. It's called Squat Check. For the first five minutes I'll present it the way I would to a customer, say the owner of a gym. Then I'll show you how it works, what I checked, and where it went wrong.
>
> So, as a gym owner: your members squat when no coach is watching. They can film themselves, but then they have to judge the video themselves. And two coaches may give them two different answers.
>
> Squat Check takes a side-view video, finds every rep, and checks it against one written standard. Every result shows the measurement, the moment in the video, and the page of the standard it came from. If the video can't show something, it says so.

## Scene 2. Upload (1:00–2:15)

**APP:** Click **Upload a video** and pick `common_sample.mp4`. Let the progress screen run while you talk.

**SAY:**
> Your member opens a link and picks a video. There's nothing to install and no account.
>
> The analysis runs inside their browser, so the video never leaves their device. People don't always want gym videos of themselves on someone else's server. It also means there's no server cost for analysing a video.
>
> They can see what it's doing at each step. It usually takes about a minute.

## Scene 3. The result (2:15–3:30)

**APP:** Point at the four numbers, **Fix first**, then the **AI coach** box. Play one rep.

**SAY:**
> Here's what they get. Two reps. Nothing meets the standard, three checks don't, and nine can't be assessed from this video. I'll come back to that nine, because it's deliberate.
>
> The first thing to fix is depth: this lifter isn't going low enough. Below that is an explanation in plain words, with page numbers.
>
> On the video they can see what the app saw: the body points, the plate, and the path of the bar.

*If the coach is still writing: "The explanation takes a few more seconds. The results are already final without it."*

## Scene 4. A good squat, and two objections (3:30–5:00)

**APP:** Go to app B. Upload the JET Coaching clip (about 45 seconds; cut the wait). Scroll to the green depth card.

**SAY:**
> It isn't only there to find faults. This is a public clip from JET Coaching: three deep squats without a bar. Depth meets the standard on all three. The bar checks say "cannot assess", because there's no bar to measure.
>
> If I were the gym owner, I'd have two objections.
>
> First: does this replace my coaches? No. It checks six things from one side. A coach sees much more. This is for the sets nobody is watching.
>
> Second: what if my coaches teach it differently? Then you change the standard. It's a separate file, and I'll change a rule in front of you in a few minutes.
>
> Before selling this, I'd want to find out from a few real gyms whether "cannot assess" builds trust or just annoys people. I haven't done that yet.

---

# Part 2: how it works (about 10 minutes)

Every scene here goes the same way: **APP** shows the feature, then **CUT TO CODE** shows what does it.

## Scene 5. The path from video to result (5:00–6:15)

**APP:** Open **04 How it works**. Scroll slowly.

**SAY:**
> Now, how it works.
>
> There are five steps. A pose model, Google's MediaPipe, finds the body points in each frame. A plate tracker finds the bar. Then the app finds the reps, and measures six things: depth, bar over the middle of the foot, bar path, back angle, knee position and hip drive. Last, a rule engine compares each measurement with the standard.

**CUT TO CODE (tab 1):** [pipeline.ts:73-88](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/pipeline.ts#L73-L88)

**SAY:**
> Here's that path in the code. Capture the frames. Turn them into reps and measurements. Then run one extra check at the bottom of each rep, which I'll come to.
>
> No language model decides the result. I chose that on purpose: ordinary code is easier to check, and the same measurement and rule always give the same answer.
>
> The main trade-off was running everything in the browser. It's private and free to run, but it depends on the user's device and browser.

## Scene 6. One result in detail (6:15–7:30)

**APP:** Go back to app A, where the sample is still open. Click **Rep 1**, go to the depth card and click the time, **1.68 s · frame 50**.

**SAY:**
> This is your sample video, and the depth result on rep one.
>
> Your document says the crease of the hip must go below the top of the kneecap. Here the hip stayed above it by about twenty-five percent of the thigh length, plus or minus twelve.
>
> I click the time, and the video jumps to that frame, so you can check it yourself. Solid points were seen clearly. Hollow ones are estimates, and an estimated point is never used for a pass or a fail.

**CUT TO CODE (tab 2):** [process.ts:486-489](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/process.ts#L486-L489)

**SAY:**
> This is that number. It estimates the top of the kneecap, then measures how far the hip is below it, as a percentage of the thigh. So the lifter's height doesn't matter.

**CUT TO CODE (tab 3):** [skill.ts:151-152](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/skill/skill.ts#L151-L152)

**SAY:**
> And this line makes the decision. If the value clears the limit by more than its error margin, it meets. If it misses by more than the margin, it doesn't. Anything in between is "cannot assess".

## Scene 7. When the video isn't good enough (7:30–9:30)

**APP:** Click **Rep 2** and show its depth card.

**SAY:**
> Now the same check on rep two. Cannot assess.
>
> The app also shows the pose model a mirror image of the bottom of the squat. It's the same squat, so the answer should be the same. On rep two it moved by about thirty percent of the thigh length. If the model doesn't agree with itself, the app shouldn't sound sure.

**CUT TO CODE (tab 4):** [process.ts:810-813](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/process.ts#L810-L813)

**SAY:**
> Here it is. If the mirrored answer moved by more than the error margin, the margin grows to match.
>
> This came from testing. A mirrored copy of this video once got "meets" on depth, while the original got "does not meet". A confident wrong answer is the worst kind of mistake, so the app now has this check.

**APP:** Go to app B, click **New video** and upload `lowres.webm` (about 35 seconds; cut the wait). Show the warning, then a depth card.

**SAY:**
> You also asked for a difficult recording. This is your sample shrunk to a very small size, so I know what the right answer is.
>
> An early version said depth "meets" here. That was wrong. Now it warns that the lifter is too small in the picture, refuses to judge the body position, and says how to film it better.

## Scene 8. Change a rule, change the result (9:30–11:15)

**APP:** Go to app A. Open **03 The standard**. Scroll through the table, then down to the editor. Find the depth rule (the first `meets_when`): `meets_when: { op: gt, value: 0 }`

**SAY:**
> You said you might change a rule, so here's what happens.
>
> This is your document turned into a skill file. It has thirty short quotes with page numbers, and a script checks that each quote really is on its page. It also lists what a side view can't show, like stance width, and why.
>
> Here's the depth rule. Zero means the hip must be below the kneecap. I'll relax it to minus forty.

**APP:** Change `0` to `-40`. Click **Apply and re-assess**. Open **01 Analyse** and show rep 1 depth. It now says **Meets**.

**SAY:**
> Same video, same measurement, but now it meets the rule. I'll try something closer: minus thirty.

**APP:** Go back to **03 The standard**, change `-40` to `-30`, apply, and open rep 1 again. It now says **Cannot assess**.

**SAY:**
> Now it's too close to call. The measurement is about five away from the limit, and the error margin is twelve.

**CUT TO CODE (tab 5):** [criteria.yaml:67-74](https://github.com/ganesh-codes404/squat-check/blob/571ff71/skill/criteria.yaml#L67-L74)

**SAY:**
> This is the same rule in the repo. It holds the limit, and it says whether that limit comes from the document or is my own tolerance. This one is your document's. Where the document only says "about" or "a little", I had to pick a number, and it's labelled as mine.

**CUT TO CODE (tab 6):** [App.tsx:165-173](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/App.tsx#L165-L173)

**SAY:**
> And this runs when I press apply. It reads the edited rules and assesses the same measurements again. It doesn't analyse the video again, so the result changes straight away.

**APP:** Open **03 The standard**, click **Reset to original**, then **Apply and re-assess** (reset alone only changes the text). Open **01 Analyse** and show that rep 1 depth is **Does not meet** again.

**SAY:**
> Back to the original rule, and the original result.

## Scene 9. Looking into a wrong result (11:15–12:45)

**APP:** Open **02 Live camera** and click **Start camera**.

**SAY (before you walk in):**
> I also added a live mode, which you didn't ask for. It checks that your whole body is in view and counts reps. It gives no verdicts. When you record a set, the recording goes through the same full analysis as an upload.
>
> Watch the counter as I walk in.

**APP:** Walk into view, stand still for two seconds, do two squats side-on, then walk out.

**SAY (after):**
> When I first tried this on my own webcam, just walking around added reps. The counter only watched how far the hips dropped in the picture, and walking away from the camera looks the same. The automated tests had all passed, because nobody walks in the test videos.

**CUT TO CODE (tab 7):** [live.ts:134-138](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/live.ts#L134-L138)

**SAY:**
> This is part of the fix. Somewhere in the movement the legs must really fold: the thigh tips far enough, or the knee bends far enough. A walking step does neither. A second check drops the movement if the feet move.
>
> It isn't perfect. From an angled view, if the plate hides the hips, the live counter can still miss a squat.

*If the counter is wrong on camera, don't hide it: "That's the limit I mean. The live count is only a guide. The full analysis of the recording is what counts."*

## Scene 10. How I used AI, and what I checked (12:45–14:00)

**APP:** App A, **01 Analyse**. Point at the **AI coach** box.

**SAY:**
> Inside the app, a language model writes this explanation. It gets the measurements and quotes as text, never the video.

**CUT TO CODE (tab 8):** [coach.ts:139-150](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/coach/coach.ts#L139-L150)

**SAY:**
> And its text is checked. If it uses a number that isn't in its input, or contradicts the result, that text is thrown away.
>
> I built the app with Claude Code. I set the direction and decided what counted as proof. The AI wrote nearly all the code and tests.
>
> It made mistakes. The clearest one: an early version said the lifter's heels were lifting, with a number and advice from the document. In the frames, the shoes were flat on the floor. The model's heel point was sliding up the ankle. So the app now says heel contact can't be judged from this view.
>
> The biggest check was on real YouTube videos. The app gave ninety confident results, and sixty-nine of them were wrong or not supported by the frames. After the fixes it gives twenty-three. It says less now, but I trust it more.

## Scene 11. What's done, what isn't, and close (14:00–15:00)

**APP:** App A, home page.

**SAY:**
> So, where it stands. The whole path works on a new video: upload, analysis, overlay and feedback. Nothing is mocked. One manual step: YouTube and Drive links need a small helper running on your computer. Uploads don't.
>
> It took roughly six hours of agent time over several sessions, plus my own review. Analysing a video costs nothing to run.
>
> What isn't solved: it needs one person, filmed square from the side, in a Chrome-type browser. It often says "cannot assess". And results can change with the browser's graphics setup. On one dark, tilted test video, my recorded run caught the tilt, but a normal browser run missed it and gave results it shouldn't have. I'd fix that first. After that, I'd test with more lifters and compare with a coach's own judgement.
>
> If you'd like to send a new video or change a rule, I'm happy to do it live. Thank you for your time.

---

## If something goes wrong

| Problem | What to do or say |
|---|---|
| The coach doesn't answer | "The coach is optional. The results are the same without it." Carry on. |
| Your numbers differ slightly | Normal. Say "about". The verdicts should match. |
| A verdict differs from this script | Check that the address ends in `?delegate=CPU`, reload and run it again. |
| A rule edit shows an error | Click **Reset to original**, retype only the number, and apply. |
| They ask about the tilted video | Don't play it down. The app couldn't read the floor line, so it skipped the tilt check instead of refusing to judge. |
| The camera is blocked | Click the camera icon in the address bar and allow it. Or skip scene 9's demo and only tell the story. |
| The analysis is very slow | Keep the tab in front. Pause the screen recording while it runs. |

## What you should see

| | Sample video | JET Coaching clip | Difficult video (`lowres`) |
|---|---|---|---|
| Reps | 2 | 3 | 2 |
| Meets / doesn't / can't assess | 0 / 3 / 9 | 8 / 0 / 10 | 0 / 2 / 10 |
| Depth | Rep 1 about −25 ± 12 %: doesn't meet. Rep 2 about −15 ± 31 %: can't assess | About +42, +38 and +46 %: meets | Can't assess: too small in the picture |
| Bar path | 0.37 on both reps, limit 0.25: doesn't meet | No bar | 0.44 and 0.42: doesn't meet |
| Waiting time | About 60 s, then 10–25 s for the coach | About 45 s, then about 12 s | About 35 s |

## 6-minute version

Only use this if they ask for something shorter. Keep scenes 1, 2, 3, 6, 8 and 11, and the difficult video from scene 7. Cut every wait. For code, show only tab 3 in scene 6 and tab 5 in scene 8. In scene 8, do only the −40 change. Add one line from scene 10: "Sixty-nine of the app's first ninety confident results on YouTube videos didn't hold up against the frames, so I made it stricter."
