# Candidates — A Cat Secretly Running a Christmas Bakery

Slug: u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf
Fee: FREE (kit fee=null; `fee show` -> HTTP 404 no_entry_fee, free to enter)
Gate: /output/entry.png, whole PNG or JPEG, <=1 MiB, 1024x1024.
Judge order: 1 cat in charge of a festive bakery full of holiday bakes
2 sells the secret (caught in the act, managing ovens/counters, humans away)
3 holiday bakery warmth (gingerbread, mince pies, wreath, string lights,
snowy window, cosy palette) 4 composition and craft 5 originality and charm.
Small lettering may add to the joke; detail for its own sake does not count.
Judge persona: art director who loves warm storybook illustration and quiet
visual comedy.
Skills: ai-image-prompting + illustrator + eval-frameworks, read fully.
Method: 5-layer prompts (subject/context/style/composition/technical),
negative constraints (no watermark/logo/humans/extra limbs, only CLOSED
lettering), concept before rendering, focal point <2s, rubric head-to-head
sliced by judge criterion (eval-frameworks), iterate one variable at a time.

## Concepts compared (all generated, all visually QC'd)
A. Warm storybook gouache: orange tabby, chef hat, green apron, piping
   gingerbread men, shush paw, sideways glance, brick oven with mince pies,
   CLOSED door, midnight clock, flour pawprints. Subject 5, secret 5,
   warmth 5, craft 5, originality 4. Weakness: busy shelves, an odd hanging
   oven mitt read as a spare limb.
B. Stylized 3D CGI: grey tuxedo cat in Santa hat pulling a mince-pie tray
   from the oven, startled caught expression, order tickets, service bell,
   CLOSED door. Subject 5, secret 5, warmth 5, craft 5, originality 4.
   Weakness: Santa hat reads costume over chef-in-charge; scribbled order
   tickets risk gibberish-text penalty; CGI fights the judge's stated
   storybook taste.
C. Flat vector poster: black cat seen through an arched snowy window,
   ringing a bell, balancing gingerbread tray, CLOSED sign. Subject 4,
   secret 4 (bell-ringing contradicts secrecy), warmth 5, craft 4,
   originality 5 (window diorama). Weakness: cat smaller, less craft depth
   against painterly rivals.

## Iteration
A won the head-to-head: it matches the judge persona exactly and stacks
every secret cue (shush, glance, CLOSED, midnight, pawprints, empty room).
A2 regenerated one variable set: cat much larger and central, background
uncluttered, hanging mitt removed, exactly two front paws, clock at
midnight, CLOSED sign larger. A2 beat A on composition/craft and secret
clarity with equal warmth. A2 shipped after a genuine second editing pass
(gentle colour/contrast/brightness lift + unsharp mask, JPEG quality 88).

## 3x analysis
1. Criteria/rules: on-subject in one frame; secret sold by five stacked
   cues; warmth by gingerbread/mince pies/wreath/lights/snowy window;
   only lettering is the joke sign CLOSED; gate exact.
2. Judge perspective: chef-hat cat + piping tray + shush reads in under
   two seconds at thumbnail size; storybook gouache is the judge's stated
   love; quiet comedy, not a stock holiday picture with a cat added —
   the cat is plainly running the place alone at midnight.
3. Failure modes: fee free verified before building; JPEG-in-entry.png
   explicitly allowed by the gate; 1024x1024; bytes under 1 MiB; paws
   clean, no extra limbs, no gibberish text, no watermark, no humans.

## 3x file review
1. Viewed final entry.png at full size and 256px thumbnail: cat, shush,
   gingerbread tray, oven, CLOSED and midnight clock all read; no
   watermark or stray text.
2. Re-checked every named requirement against the files (main.py
   entrypoint, README with 3 badges, LICENSE MIT, CANDIDATES, entry image).
3. Verified pushed HEAD fresh clone matches reviewed files and main.py
   runs with python3 -P -s, writing a byte-identical /output/entry.png.
