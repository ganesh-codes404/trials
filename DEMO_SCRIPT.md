# Squat Check demo script

15 minutes, 11 scenes.

**DO** = what to do on the laptop. **CODE** = switch to that browser tab. Everything else is what you say.

---

## Before you record

1. Use Google Chrome. Turn on Do Not Disturb on the laptop and the phone.
2. First tab (app A, Cmd+1): https://ganesh-codes404.github.io/squat-check/?delegate=CPU
3. Next, open these eight code tabs in order, zoomed to 150%:

   - Code tab 1 (Cmd+2): [pipeline.ts:73-88](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/pipeline.ts#L73-L88)
   - Code tab 2 (Cmd+3): [process.ts:486-489](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/process.ts#L486-L489)
   - Code tab 3 (Cmd+4): [skill.ts:151-152](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/skill/skill.ts#L151-L152)
   - Code tab 4 (Cmd+5): [process.ts:810-813](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/process.ts#L810-L813)
   - Code tab 5 (Cmd+6): [criteria.yaml:67-74](https://github.com/ganesh-codes404/squat-check/blob/571ff71/skill/criteria.yaml#L67-L74)
   - Code tab 6 (Cmd+7): [App.tsx:165-173](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/App.tsx#L165-L173)
   - Code tab 7 (Cmd+8): [live.ts:134-138](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/live.ts#L134-L138)
   - Code tab 8 (click the tab): [coach.ts:139-150](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/coach/coach.ts#L139-L150)

4. Last tab (app B, Cmd+9): the app again, for the other two videos.
5. Videos are on your Desktop: `common_sample.mp4`, the JET Coaching clip and `lowres.webm`.
6. Upload the sample once and check that rep 1 depth says **Does not meet**.

---

# Part 1: the product, as I'd present it to a customer (about 5 minutes)

## 1. Opening

*0:00 to 1:00*

**DO:** App A, home page. Don't click yet.

Hi, I'm Ganesh, and this is my submission for the squat analysis assignment.

It's called Squat Check.

For the first five minutes I'll present it the way I would to a customer, say the owner of a gym.

Then I'll show you how it works, what I checked, and where it went wrong.

So, as a gym owner: your members squat when no coach is watching.

They can film themselves, but then they have to judge the video themselves.

And two coaches may give them two different answers.

Squat Check takes a side-view video, finds every rep, and checks it against one written standard.

Every result shows the measurement, the moment in the video, and the page of the standard it came from.

If the video can't show something, it says so.

---

## 2. Upload

*1:00 to 2:15*

**DO:** Click **Upload a video** and pick `common_sample.mp4`. Let the progress screen run while you talk.

Your member opens a link and picks a video.

There's nothing to install and no account.

The analysis runs inside their browser, so the video never leaves their device.

People don't always want gym videos of themselves on someone else's server.

It also means there's no server cost for analysing a video.

They can see what it's doing at each step.

It usually takes about a minute.

---

## 3. The result

*2:15 to 3:30*

**DO:** Point at the four numbers, **Fix first**, then the **AI coach** box. Play one rep.

Here's what they get.

Two reps.

Nothing meets the standard, three checks don't, and nine can't be assessed from this video.

I'll come back to that nine, because it's deliberate.

The first thing to fix is depth: this lifter isn't going low enough.

Below that is an explanation in plain words, with page numbers.

On the video they can see what the app saw: the body points, the plate, and the path of the bar.

(If the coach is still writing: "The explanation takes a few more seconds. The results are already final without it.")

---

## 4. A good squat, and two objections

*3:30 to 5:00*

**DO:** Go to app B. Upload the JET Coaching clip (about 45 seconds; cut the wait). Scroll to the green depth card.

It isn't only there to find faults.

This is a public clip from JET Coaching: three deep squats without a bar.

Depth meets the standard on all three.

The bar checks say "cannot assess", because there's no bar to measure.

If I were the gym owner, I'd have two objections.

First: does this replace my coaches?

No.

It checks six things from one side.

A coach sees much more.

This is for the sets nobody is watching.

Second: what if my coaches teach it differently?

Then you change the standard.

It's a separate file, and I'll change a rule in front of you in a few minutes.

Before selling this, I'd want to find out from a few real gyms whether "cannot assess" builds trust or just annoys people.

I haven't done that yet.

---

# Part 2: how it works (about 10 minutes)

## 5. The path from video to result

*5:00 to 6:15*

**DO:** Open **04 How it works**. Scroll slowly.

Now, how it works.

There are five steps.

A pose model, Google's MediaPipe, finds the body points in each frame.

A plate tracker finds the bar.

Then the app finds the reps, and measures six things: depth, bar over the middle of the foot, bar path, back angle, knee position and hip drive.

Last, a rule engine compares each measurement with the standard.

**CODE:** tab 1 (Cmd+2), pipeline.ts:73-88.

Here's that path in the code.

Capture the frames.

Turn them into reps and measurements.

Then run one extra check at the bottom of each rep, which I'll come to.

No language model decides the result.

I chose that on purpose: ordinary code is easier to check, and the same measurement and rule always give the same answer.

The main trade-off was running everything in the browser.

It's private and free to run, but it depends on the user's device and browser.

---

## 6. One result in detail

*6:15 to 7:30*

**DO:** Go back to app A, where the sample is still open. Click **Rep 1**, go to the depth card and click the time, **1.68 s · frame 50**.

This is your sample video, and the depth result on rep one.

Your document says the crease of the hip must go below the top of the kneecap.

Here the hip stayed above it by about twenty-five percent of the thigh length, plus or minus twelve.

I click the time, and the video jumps to that frame, so you can check it yourself.

Solid points were seen clearly.

Hollow ones are estimates, and an estimated point is never used for a pass or a fail.

**CODE:** tab 2 (Cmd+3), process.ts:486-489.

This is that number.

It estimates the top of the kneecap, then measures how far the hip is below it, as a percentage of the thigh.

So the lifter's height doesn't matter.

**CODE:** tab 3 (Cmd+4), skill.ts:151-152.

And this line makes the decision.

If the value clears the limit by more than its error margin, it meets.

If it misses by more than the margin, it doesn't.

Anything in between is "cannot assess".

---

## 7. When the video isn't good enough

*7:30 to 9:30*

**DO:** Click **Rep 2** and show its depth card.

Now the same check on rep two.

Cannot assess.

The app also shows the pose model a mirror image of the bottom of the squat.

It's the same squat, so the answer should be the same.

On rep two it moved by about thirty percent of the thigh length.

If the model doesn't agree with itself, the app shouldn't sound sure.

**CODE:** tab 4 (Cmd+5), process.ts:810-813.

Here it is.

If the mirrored answer moved by more than the error margin, the margin grows to match.

This came from testing.

A mirrored copy of this video once got "meets" on depth, while the original got "does not meet".

A confident wrong answer is the worst kind of mistake, so the app now has this check.

**DO:** Go to app B, click **New video** and upload `lowres.webm` (about 35 seconds; cut the wait). Show the warning, then a depth card.

You also asked for a difficult recording.

This is your sample shrunk to a very small size, so I know what the right answer is.

An early version said depth "meets" here.

That was wrong.

Now it warns that the lifter is too small in the picture, refuses to judge the body position, and says how to film it better.

---

## 8. Change a rule, change the result

*9:30 to 11:15*

**DO:** Go to app A. Open **03 The standard**. Scroll through the table, then down to the editor. Find the depth rule (the first `meets_when`): `meets_when: { op: gt, value: 0 }`

You said you might change a rule, so here's what happens.

This is your document turned into a skill file.

It has thirty short quotes with page numbers, and a script checks that each quote really is on its page.

It also lists what a side view can't show, like stance width, and why.

Here's the depth rule.

Zero means the hip must be below the kneecap.

I'll relax it to minus forty.

**DO:** Change `0` to `-40`. Click **Apply and re-assess**. Open **01 Analyse** and show rep 1 depth. It now says **Meets**.

Same video, same measurement, but now it meets the rule.

I'll try something closer: minus thirty.

**DO:** Go back to **03 The standard**, change `-40` to `-30`, apply, and open rep 1 again. It now says **Cannot assess**.

Now it's too close to call.

The measurement is about five away from the limit, and the error margin is twelve.

**CODE:** tab 5 (Cmd+6), criteria.yaml:67-74.

This is the same rule in the repo.

It holds the limit, and it says whether that limit comes from the document or is my own tolerance.

This one is your document's.

Where the document only says "about" or "a little", I had to pick a number, and it's labelled as mine.

**CODE:** tab 6 (Cmd+7), App.tsx:165-173.

And this runs when I press apply.

It reads the edited rules and assesses the same measurements again.

It doesn't analyse the video again, so the result changes straight away.

**DO:** Open **03 The standard**, click **Reset to original**, then **Apply and re-assess** (reset alone only changes the text). Open **01 Analyse** and show that rep 1 depth is **Does not meet** again.

Back to the original rule, and the original result.

---

## 9. Looking into a wrong result

*11:15 to 12:30*

**CODE:** tab 7 (Cmd+8), live.ts:134-138. Don't open the live camera, just tell the story.

Here's one wrong result I looked into myself.

I also added a live camera mode that counts reps while you film.

It gives no verdicts.

When I tried it on my own webcam, just walking around added reps.

The counter only watched how far the hips dropped in the picture, and walking away from the camera looks the same.

The tests had all passed, because nobody walks in the test videos.

This is part of the fix.

Somewhere in the movement the legs must really fold: the thigh tips far enough, or the knee bends far enough.

A walking step does neither.

A second check drops the movement if the feet move.

It isn't perfect.

From an angled view, if the plate hides the hips, the live counter can still miss a squat.

---

## 10. How I used AI, and what I checked

*12:30 to 13:45*

**DO:** App A, **01 Analyse**. Point at the **AI coach** box.

Inside the app, a language model writes this explanation.

It gets the measurements and quotes as text, never the video.

**CODE:** tab 8 (click the tab), coach.ts:139-150.

And its text is checked.

If it uses a number that isn't in its input, or contradicts the result, that text is thrown away.

I built the app with Claude Code.

I set the direction and decided what counted as proof.

The AI wrote nearly all the code and tests.

It made mistakes.

The clearest one: an early version said the lifter's heels were lifting, with a number and advice from the document.

In the frames, the shoes were flat on the floor.

The model's heel point was sliding up the ankle.

So the app now says heel contact can't be judged from this view.

The biggest check was on real YouTube videos.

The app gave ninety confident results, and sixty-nine of them were wrong or not supported by the frames.

After the fixes it gives twenty-three.

It says less now, but I trust it more.

---

## 11. What's done, what isn't, and close

*13:45 to 15:00*

**DO:** App A, home page.

So, where it stands.

The whole path works on a new video: upload, analysis, overlay and feedback.

Nothing is mocked.

One manual step: YouTube and Drive links need a small helper running on your computer.

Uploads don't.

It took roughly six hours of agent time over several sessions, plus my own review.

Analysing a video costs nothing to run.

What isn't solved: it needs one person, filmed square from the side, in a Chrome-type browser.

It often says "cannot assess".

And results can change with the browser's graphics setup: in one test browser, depth on rep one of your sample came out as "cannot assess" instead of "does not meet".

I'd work on that first.

After that, I'd test with more lifters and compare with a coach's own judgement.

If you'd like to send a new video or change a rule, I'm happy to do it live.

Thank you for your time.

---

## If something goes wrong

**The coach doesn't answer:** "The coach is optional. The results are the same without it." Carry on.

**Your numbers differ slightly:** Normal. Say "about". The verdicts should match.

**A verdict differs from this script:** Check that the address ends in `?delegate=CPU`, reload and run it again.

**A rule edit shows an error:** Click **Reset to original**, retype only the number, and apply.

**They ask about different browsers:** Say it plainly: borderline results can change, because each setup draws the video slightly differently. The evidence page lists what changed.

**The analysis is very slow:** Keep the tab in front. Pause the screen recording while it runs.

## What you should see

- **Common sample:** 2 reps. 0 meet, 3 don't, 9 can't be assessed. About 60 seconds.
- **JET Coaching clip:** 3 reps. 8 meet, 0 don't, 10 can't be assessed. About 45 seconds.
- **lowres.webm:** 2 reps. 0 meet, 2 don't, 10 can't be assessed. About 35 seconds.
