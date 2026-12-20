# Squat Check demo script

15 minutes, 11 scenes.

**DO** = what to do on the laptop. **CODE** = switch to that browser tab. Everything else is what you say.

**How to read it:** one block is one breath. Finish the block, breathe at the gap, look up, then go on. If you slip, stop, breathe, and say the whole block again. You can cut the slip out later.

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

# Part 1: the product (about 5 minutes)

## 1. Opening

*0:00 to 1:00*

**DO:** App A, home page. Don't click yet.

Hi, I'm Ganesh.  
This is my squat analysis app.  
It's called Squat Check.

First, I'll show it to you  
the way I'd show a customer.  
Let's say you own a gym.

After that, I'll show you how it works,  
and where it went wrong.

So, you own a gym.  
Your members train  
when no coach is around.

They can film themselves.  
But who checks the video?

That's what this app does.  
You give it a video from the side.  
It finds every rep.  
Then it checks each one  
against one written guide.

For every result, you see the number,  
the moment in the video,  
and the page in the guide.

And if the video can't show something,  
the app tells you.

---

## 2. Upload

*1:00 to 2:15*

**DO:** Click **Upload a video** and pick `common_sample.mp4`. Let the progress screen run while you talk.

Your member opens a link  
and picks a video.  
That's all.  
No install, and no account.

The video stays on their own device.  
All the work happens in the browser.

That matters.  
Not everyone wants their gym video  
on someone else's server.

It also keeps the cost down.  
I don't pay for a server  
to study each video.

While it runs,  
you can see each step.  
It takes about a minute.

---

## 3. The result

*2:15 to 3:30*

**DO:** Point at the four numbers, **Fix first**, then the **AI coach** box. Play one rep.

And here's the result.

It found two reps.  
No checks passed.  
Three did not pass.  
And nine say "cannot assess".

Nine is a lot.  
I did that on purpose,  
and I'll explain why later.

The first thing to fix is depth.  
This lifter needs to go lower.

Below that, you get the reason  
in plain words,  
with page numbers.

(If the coach is still writing, say: "The words take a few more seconds. The results are already done.")

Now look at the video.  
You can see the body points,  
the plate,  
and the path of the bar.

---

## 4. A good squat, and two questions

*3:30 to 5:00*

**DO:** Go to app B. Upload the JET Coaching clip (about 45 seconds; cut the wait). Scroll to the green depth card.

The app can also say "well done".

This is a public clip  
from JET Coaching.  
Three deep squats, with no bar.

Depth is good on all three.  
The bar checks say "cannot assess",  
because there is no bar.

Now, if I owned the gym,  
I'd ask two things.

One.  
Does this replace my coaches?  
No.  
It looks at six things, from one side.  
A coach sees much more.  
This is for when no coach is there.

Two.  
What if my coaches teach it another way?  
Then you change the guide.  
I'll do that in front of you, soon.

There's one thing I don't know yet.  
Will people trust an app  
that says "I can't tell"?  
I'd ask a few real gyms  
before I try to sell it.

---

# Part 2: how it works (about 10 minutes)

## 5. From video to result

*5:00 to 6:15*

**DO:** Open **04 How it works**. Scroll slowly.

Now, how does it work?

First, a model from Google  
finds the body in each frame.  
Next, the app finds the plate.  
That tells it where the bar is.

Then it finds the reps.  
And it measures six things.

Depth.  
Bar over the foot.  
Bar path.  
Back angle.  
Knee position.  
And hip drive.

Last, it checks each number  
against the rules.

**CODE:** tab 1 (Cmd+2), [pipeline.ts:73-88](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/pipeline.ts#L73-L88).

Here is that path in the code.

Get the frames.  
Find the reps, and measure them.  
Then do one more check  
at the bottom of each rep.  
I'll come back to that one.

The AI coach does not decide the result.  
Plain code does.  
I chose that on purpose,  
because plain code is easy to check.

There's a trade-off, too.  
It all runs in the browser.  
That's private, and it's free to run.  
But it depends on your device.

---

## 6. One result up close

*6:15 to 7:30*

**DO:** Go back to app A, where the sample is still open. Click **Rep 1**, go to the depth card and click the time, **1.68 s · frame 50**.

This is your sample video.  
Let's look at depth, on rep one.

Your guide says the hip must go  
below the top of the knee.  
Here, it stayed above.

By how much?  
About twenty-five percent  
of the thigh length.  
Give or take twelve.

I click the time,  
and the video goes to that frame.  
So you can check it yourself.

A solid dot means  
the app saw that point clearly.  
A hollow dot is a guess.  
The app never uses a guess  
to pass or fail you.

**CODE:** tab 2 (Cmd+3), [process.ts:486-489](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/process.ts#L486-L489).

This is where that number is made.

It finds the top of the knee.  
Then it checks how far  
the hip is below it.  
It divides that by the thigh length.  
So it works for tall and short people.

**CODE:** tab 3 (Cmd+4), [skill.ts:151-152](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/skill/skill.ts#L151-L152).

And this line makes the call.

Every number has an error margin.

If you clear the limit  
by more than the margin, you pass.  
If you miss it  
by more than the margin, you don't.

Anything in between  
is "cannot assess".

---

## 7. When the video isn't good enough

*7:30 to 9:30*

**DO:** Click **Rep 2** and show its depth card.

Now the same check, on rep two.  
It says "cannot assess".  
Why?

The app flips the picture,  
like a mirror,  
and asks the model again.

It's the same squat.  
So the answer should be the same.

But here, it moved  
by about thirty percent.

The model doesn't agree with itself.  
So the app should not sound sure.

**CODE:** tab 4 (Cmd+5), [process.ts:810-813](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/process.ts#L810-L813).

Here it is in the code.

If the mirror answer moves  
by more than the margin,  
the margin grows to match.

This came from a real mistake.

I tested a mirror copy of your video.  
The real one failed on depth.  
The mirror copy passed.

It was wrong,  
and it sounded sure.  
That's the worst kind of mistake.  
So I added this check.

**DO:** Go to app B, click **New video** and upload `lowres.webm` (about 35 seconds; cut the wait). Show the warning, then a depth card.

You also asked for a hard video.

This is your sample again,  
but made very small.  
So I know what the answer should be.

An early version passed it on depth.  
That was wrong.

Now it gives a warning.  
It says the person is too small  
in the picture.  
It won't judge the body.  
And it tells you  
how to film it better.

---

## 8. Change a rule

*9:30 to 11:15*

**DO:** Go to app A. Open **03 The standard**. Scroll down the page to **02 Edit the skill**. Scroll *inside the text box* to the depth rule, or press Cmd+F and search for `op: gt`. The line is `meets_when: { op: gt, value: 0 }`.

You said you might change a rule.  
So let's try it.

This is your guide,  
turned into a file the app can read.

It has thirty short quotes,  
each with a page number.  
A script checks  
that every quote is on its page.

It also lists  
what a side view can't show.

Here is the rule for depth.  
Zero means the hip  
must go below the knee.  
I'll change it to minus forty.

**DO:** Change `0` to `-40`. Click **Apply and re-assess**. Open **01 Analyse** and show rep 1 depth. It now says **Meets**.

It's the same video.  
It's the same number.  
But now it passes.

Let's try one more.  
Minus thirty.

**DO:** Go back to **03 The standard**, change `-40` to `-30`, apply, and open rep 1 again. It now says **Cannot assess**.

Now it's too close to call.

We are about five away from the limit.  
But the margin is twelve.

**CODE:** tab 5 (Cmd+6), [criteria.yaml:67-74](https://github.com/ganesh-codes404/squat-check/blob/571ff71/skill/criteria.yaml#L67-L74).

This is the same rule in the code.

It also says  
where the limit came from.  
This one is from your guide.

Some parts of the guide  
only say "about", or "a little".  
There, I had to pick a number.  
And the app says that it's mine.

**CODE:** tab 6 (Cmd+7), [App.tsx:165-173](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/App.tsx#L165-L173).

This runs when I click apply.

It reads the new rule.  
Then it checks the same numbers again.  
It doesn't need to  
go through the video again.  
So it's very fast.

**DO:** Open **03 The standard**, click **Reset to original**, then **Apply and re-assess**. Open **01 Analyse** and show that rep 1 depth is **Does not meet** again.

And now I'll put it back.  
Old rule, old result.

---

## 9. A bug I found

*11:15 to 12:30*

**CODE:** tab 7 (Cmd+8), [live.ts:134-138](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/analysis/live.ts#L134-L138). Don't open the live camera, just tell the story.

Let me tell you about a bug.

I also built a live camera mode.  
It counts your reps as you film.

One day, I tried it on my webcam.  
I walked in front of it,  
and the count went up.  
I had not done one squat.

Why?  
It only looked at  
how far the hips went down.  
When you walk away from a camera,  
your hips move in the picture, too.

All the tests had passed.  
But nobody walks in the test videos.

This is part of the fix.

Now the legs have to bend.  
A walking step doesn't bend them enough.  
And if your feet move,  
the app drops that rep.

It's not perfect.  
If the plate hides your hips,  
it can still miss a squat.

---

## 10. How I used AI

*12:30 to 13:45*

**DO:** App A, **01 Analyse**. Point at the **AI coach** box.

An AI writes these words.  
That's the only job it has.

It gets the numbers and the quotes.  
It never gets the video.

**CODE:** tab 8 (click the tab), [coach.ts:139-150](https://github.com/ganesh-codes404/squat-check/blob/571ff71/src/coach/coach.ts#L139-L150).

And the app checks what it writes.

If it makes up a number,  
that text is thrown away.  
If it goes against the result,  
that text is thrown away, too.

I also built the app with AI.  
I used Claude Code.

I set the goal,  
and I chose what counts as proof.  
The AI wrote almost all the code.

And it made mistakes.

Here's one.  
It said the lifter's heels came up.  
It had a number, and it had advice.

But look at the video.  
The shoes are flat on the floor.

The model had put the heel point  
in the wrong place.  
So now, the app does not judge heels.

Then I ran it on real YouTube videos.

It gave ninety results  
that sounded sure.  
Sixty-nine did not hold up.

After the fixes, it gives twenty-three.  
It says less now.  
But I trust it more.

---

## 11. Where it stands

*13:45 to 15:00*

**DO:** App A, home page.

So, where are we now?

It works on a new video,  
from start to end.  
Nothing is faked.

There's one extra step.  
For a YouTube or Drive link,  
you need to run a small helper.  
For an upload, you don't.

It took about six hours of AI work,  
plus my own time to review.

What's still hard?

It needs one person,  
filmed from the side.  
I've only tested it  
in the browser Chrome is built on.  
And it often says "cannot assess".

The browser can change a result, too.  
In one test browser,  
depth on rep one of your sample  
said "cannot assess".  
I'd work on that first.

Then I'd test more people,  
and ask a real coach to check.

If you have a new video,  
or a rule you want to change,  
I'm happy to try it live.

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
