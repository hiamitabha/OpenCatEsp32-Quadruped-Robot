# Session Prompts — 2026-06-15

A chronological record of all user prompts in this session.

---

1. > I see documentation for a nested task queue and trigonometric functions at the following URL.
   > Can you look through the code base and suggest code changes to design a command which can show
   > me a cool gait on the Petoi Bittle. Also please tell me which command I can issue from the
   > serial protocol to invoke this cool gait.

2. > Yes, add the note in OpenCat.h

3. > Good attempt. I compiled and installed the firmware on the robot. But the problem is that the
   > movements are too much for the robot to stay balanced. The robot fell after the first sequence
   > of steps and could not perform the choreography. Would you like to do something simpler. Take
   > a look at examples at InstinctBittleESP_arm.h to study what a smooth motion looks like. I am
   > sure you will find something elegant that Bittle performs for me.

4. > Please commit

5. > Can you write all the notes you posted here to a file so that I can keep track. Please tell
   > me the name of the file as well.

6. > I loaded the updated firmware on my robot and it turned out to be pretty good. I am impressed.
   > Do you think you can try something fancier, something that would just wow the audience. Just
   > make sure that the robot stays safe and stable. You can use your existing knowledge to make
   > sure that the robot is stable.

7. > Commit this and update the notes

8. > Can you please summarize all the input prompts I provided to you in the course of this
   > session. If possible, please dump into a file in the Log directory.

---

## What was produced

| Prompt | Outcome |
|--------|---------|
| 1 | Added `rc` CPG dance (trot/sashay/bound) to `motion.h`; noted `T_CPG` in `OpenCat.h` |
| 2 | Updated `T_CPG` comment in `OpenCat.h:348` |
| 3 | Replaced raw CPG with skill-queue choreography (`balance→str→up→mw→nd→sit→rest`) |
| 4 | Commit `9494a94` — `Add "rc" command: a smooth balance-safe choreography` |
| 5 | Created `Log/cool-gait-notes.md` with full technical notes |
| 6 | Designed new `grv` groove skill in `InstinctBittleESP_arm.h` |
| 7 | Commit `eb88ebf` — `Add "grv" groove skill: a custom balance-safe behavior`; then designed and committed `wow` showstopper skill, commit `888dc4f` |
| 8 | This file |
