# Screen recording script: Squat Check

About 15 minutes: a 5-minute customer pitch, then a 10-minute demo, as the brief asks. A 6-minute cut is at the end.

- **DO** is what you do on screen. **SAY** is what you read out. Change the words to sound like you.
- Every step with an uploaded video or a rule change was rehearsed on the live site on 17 December. **Scene 9 (your webcam) wasn't**, so try that one first.

---

## Before you record

**Set up the screen**
- [ ] Open Chrome at `https://ganesh-codes404.github.io/squat-check/?delegate=CPU`. The ending keeps your numbers close to the ones in this script.
- [ ] Full screen, zoom 100 %, bookmarks bar hidden. Close other tabs, mail and chat. Turn on Do Not Disturb.
- [ ] Have the videos ready in Finder:
  - `samples/common_sample.mp4`
  - `evidence/raw/yt_daDK0huWvfc_bodyweight/Deep Squat - Side View - JET Coaching.mp4`
- [ ] Don't show KT.md, AI_USAGE.md, this file, the OpenRouter page or the Cloudflare page.

**Do one full practice run**
- [ ] Answer Chrome's questions about the camera and the local network now, so they don't pop up in the recording.
- [ ] Try scene 9 on your own webcam. Place it side-on, about hip height, with your whole body in view and room to walk in.
- [ ] The AI coach has about 50 free requests a day. Each upload and each rule change uses at least one.

**While recording**
- The sample takes about 60 seconds to analyse. The script talks over it. If there's silence left, cut it in editing.
- Pause for a second between scenes. It makes cutting easy.

---

# Part 1: the product (about 5 minutes)

## Scene 1. The problem (0:00–0:45)

**DO:** Home page open. Don't click yet.

**SAY:**
> Hi, I'm Ganesh. This is Squat Check.
>
> If you squat without a coach, it's hard to know if you're doing it right. You can film yourself, but then you have to judge the video yourself. And a score on its own doesn't help much if you can't see where it came from.
>
> Squat Check takes a side-view video, finds every rep, and checks it against one written standard: the squat document you gave me. Every result shows the measurement, the moment in the video, and the page it came from.
>
> And when the video can't show something, it says so. It doesn't guess.

## Scene 2. Upload (0:45–2:00)

**DO:** Click **Upload a video** and pick `common_sample.mp4`. Let the progress screen run while you talk.

**SAY:**
> Let me upload the sample video from the assignment.
>
> While it runs: there's nothing to install and no account. The analysis happens inside this browser tab, so the video never leaves my computer. That matters, because people don't always want to send gym videos of themselves to a server.
>
> It also means there's no server cost for analysing a video.
>
> Right now it's going through the video thirty frames per second. It finds the body points, like the hip, knee and ankle, and it follows the weight plate to know where the bar is.

## Scene 3. The result (2:00–3:30)

**DO:** Results page. Point at the four numbers, then the **AI coach** box. Play the video for one rep.

**SAY:**
> Here's the result. Two reps. Zero checks meet the standard, three don't, and nine can't be assessed.
>
> Nine sounds like a lot, and I'll come back to why. It's deliberate.
>
> At the top is the one thing to fix first. For this lifter it's depth.
>
> Below that, the AI coach explains it in plain words, with page numbers. The coach only writes the explanation. It doesn't decide any result.
>
> On the video you can see what the app saw: the body points, the plate and the path of the bar.

*If the coach is still writing: "The coach text takes a few more seconds. The results are already final without it."*

## Scene 4. What a good squat looks like (3:30–5:00)

**DO:** Click **New video**. Upload the JET Coaching clip (about 45 seconds; cut the wait). Then scroll straight down to **Findings** and the green depth card.

**SAY:**
> Here's the opposite case: a public clip from JET Coaching, with three deep bodyweight squats.
>
> Depth meets the standard on all three reps. The hip drops clearly below the knee, by about forty percent of the thigh length. Nothing fails here.
>
> There's no barbell in this video, so the bar checks say "cannot assess". They don't invent an answer.
>
> So who is this for? Lifters who train alone. Coaches who review clips from remote clients. And gyms that want everyone held to the same written standard, one they can read and change themselves.
>
> Now let me show you how it works.

---

# Part 2: how it works (about 10 minutes)

## Scene 5. The path from video to result (5:00–6:30)

**DO:** Open **04 How it works**. Scroll slowly as you talk.

**SAY:**
> There are five steps.
>
> One: a pose model, Google's MediaPipe, finds the body points in each frame. Two: a plate tracker finds the bar. It's plain image processing, with no training needed.
>
> Three: the app finds the reps. A rep is a clear drop and rise of the hips, with the legs actually folding.
>
> Four: it measures six things: depth, bar over the middle of the foot, bar path, back angle, knee position and hip drive. Each one gets an error margin.
>
> Five: a rule engine compares each measurement with the standard. This is ordinary code, so the same measurement and the same rule always give the same result.
>
> Only after that does a language model rewrite the explanation. It gets the measurements and quotes as text, never the video. If it mentions a number that wasn't measured, or contradicts a result, its text is thrown away.

## Scene 6. One result in detail (6:30–8:00)

**DO:** Open **01 Analyse**, click **New video** and upload `common_sample.mp4` again (cut the wait). Click **Rep 1** and go to the depth card. Click the time, **1.68 s · frame 50**, so the video jumps there.

**SAY:**
> Back to the sample, and the depth result on rep one.
>
> The document says the crease of the hip must go below the top of the kneecap. Here the hip stayed above it by about twenty-five percent of the thigh length, plus or minus twelve.
>
> I click the time, and the video jumps to that exact frame. You can check it with your own eyes: the hip is above the knee.
>
> The card also shows the rule, whether the limit comes from the document or is my own tolerance, and the page numbers. The depth rule is the document's own. The document also says the bar should move in a straight line, but it doesn't say how straight. So that limit is mine, and it's labelled "app tolerance".

## Scene 7. Why it says "cannot assess" (8:00–9:15)

**DO:** Click **Rep 2** and show its depth card.

**SAY:**
> Now the same check on rep two. Cannot assess.
>
> Here's why. The app also shows the pose model a mirror image of the bottom of the squat. It's the same squat, so the answer should be the same. On rep two, the answer moved by about thirty percent of the thigh length. If the model doesn't agree with itself, I don't think the app should sound sure.
>
> This came from testing. A mirrored copy of this video once got "meets" on depth, while the original got "does not meet". That's the worst kind of mistake, a confident wrong answer, so the app now has this check.
>
> That's why nine results here are "cannot assess". My first version gave more confident answers, and when I had them checked against the frames, four of them on this video didn't hold up.

## Scene 8. Change a rule, change the result (9:15–11:15)

**DO:** Open **03 The standard**. Scroll through the table, then down to the editor. Find the depth rule (the first `meets_when`):

`meets_when: { op: gt, value: 0 }`

**SAY:**
> The standard isn't buried in the code. It's this file, with thirty quotes from the document and their page numbers. A script checks that every quote really is on its page.
>
> It also lists what a side view can't show, like stance width or where you're looking, and why.
>
> Let me change a rule. Zero means the hip must be below the kneecap. I'll relax it to minus forty.

**DO:** Change `0` to `-40`. Click **Apply and re-assess**. Open **01 Analyse** and show the depth card on rep 1. It now says **Meets**.

**SAY:**
> Same video, same measurement, about minus twenty-five. But now it meets the rule. I didn't touch any code.
>
> Now something closer: minus thirty.

**DO:** Go back to **03 The standard**, change `-40` to `-30`, apply, and open rep 1 again. It now says **Cannot assess**.

**SAY:**
> Now it says "cannot assess". The measurement is five away from the limit, but the error margin is twelve. That's too close to call, so it doesn't.

**DO:** Open **03 The standard**, click **Reset to original**, then **Apply and re-assess** (reset alone only changes the text). Open **01 Analyse** and show that rep 1 depth is **Does not meet** again.

**SAY:**
> And back to the original rule, and the original result.

## Scene 9. Live camera, and a bug I found (11:15–13:00)

**DO:** Open **02 Live camera** and click **Start camera**. Walk into view, stand still for two seconds, do two squats side-on, then walk out.

**SAY (before you walk in):**
> There's also a live mode. It checks that your whole body is in view and counts reps while you set up. It gives no verdicts. When you record a set, the recording goes through the same full analysis as an upload.
>
> Watch the counter as I walk in.

**SAY (after):**
> This is a good example of looking into a wrong result. When I first tried this on my own webcam, just walking around added reps. The counter only watched how far the hips dropped in the picture, and walking away from the camera looks the same.
>
> Every automated test had passed, because nobody walks in the test videos.
>
> So now a rep needs the legs to fold, and the feet to stay in place. The same idea fixed another bug, where lifting the bar out of the rack was listed as a rep. After that I had seventeen videos re-run, and no verdict changed.
>
> It isn't perfect. From an angled view, if the plate hides the hips, the live counter can still miss a squat.

*If the counter is wrong on camera, don't hide it: "That's the limit I mean. The live count is only a guide. The full analysis of the recording is what counts."*

## Scene 10. How I used AI, and where it was wrong (13:00–14:15)

**DO:** Stay on the app, or open the GitHub repo at `BUILD_NOTE.md`.

**SAY:**
> I built this with Claude Code. I set the direction: a web app, the analysis in the browser, code deciding the results, and "cannot assess" over a guess. The AI wrote most of the code and tests.
>
> It also made mistakes. An early version reported that the lifter's heels were lifting. It had a number, and it looked convincing. But in the frames, the shoes were flat on the floor. The model's heel point was sliding up the ankle.
>
> Changing the limit would have hidden that. So the app now says heel contact can't be judged from this view.
>
> What I took from it: passing tests isn't enough. You have to look at the actual frames, and use the thing yourself.

## Scene 11. Limits and close (14:15–15:00)

**DO:** Go back to the home page.

**SAY:**
> To be clear about the limits: it needs one person, filmed from the side, with the whole body in view. It works from a single camera, so it can't see knees caving in or a rounded back. And it has been checked on a small set of videos, so the next step would be testing with more lifters and a coach's own labels.
>
> What it does do is give you an answer you can check: the number, the frame and the page. And it tells you when it doesn't know.
>
> The link and the code are in my submission. Thanks for watching.

---

## If something goes wrong

| Problem | What to do or say |
|---|---|
| The coach doesn't answer | "The coach is optional. The results are the same without it." Carry on. |
| Your numbers differ slightly | Normal. Say "about". The verdicts should match. |
| A verdict differs from this script | Check that the address ends in `?delegate=CPU`, reload and run it again. |
| A rule edit shows an error | Click **Reset to original**, retype only the number, and apply. |
| The camera is blocked | Click the camera icon in the address bar and allow it. Or skip scene 9's demo and only tell the story. |
| The analysis is very slow | Keep the tab in front. Pause the screen recording while it runs. |

## What you should see

| | Sample video | JET Coaching clip |
|---|---|---|
| Reps | 2 | 3 |
| Meets / doesn't / can't assess | 0 / 3 / 9 | 8 / 0 / 10 |
| Depth | Rep 1 about −25 ± 12 %: doesn't meet. Rep 2 about −15 ± 31 %: can't assess | About +42, +38 and +46 %: meets |
| Bar path | 0.37 on both reps, limit 0.25: doesn't meet | No bar |
| Waiting time | About 60 s, then 10–25 s for the coach | About 45 s, then about 12 s |

## 6-minute version

Keep scenes 1, 2, 3, 6, 8 and 11. In scene 2, cut the wait. In scene 6, don't upload again, because the sample is still open. In scene 8, do only the −40 change. Add one line from scene 9: "I found a bug by walking in front of my own webcam: it counted my steps as reps. Now the legs have to fold."
