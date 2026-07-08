# Demo Mode 🎪

Want to try HomeGlow **right now**, with zero setup? Head to the live demo:

### 👉 [demo.homeglow.dev](https://demo.homeglow.dev)

It loads a fully furnished family dashboard — chores, a shared calendar, clams and
prizes — so you can click around and get a feel for HomeGlow before installing
anything. Everything you change resets on a timer, so feel free to complete chores,
drag widgets around, and explore.

## What you'll see in the demo

- **A family** — Emma, Liam, and Noah, each with their own chores.
- **Two kinds of chores**, side by side:
  - **Reward chores** that earn *clams* — Dishes, Vacuum, Walk the dog, and a
    weekend "Wash the car" bonus. Clams add up and can be spent on **prizes** like
    a movie-night pick or an ice-cream trip.
  - **Everyday routines with no reward** — Make your bed, Brush teeth, Tidy your
    room, Homework. These show that chores **don't have to pay clams** — they can
    just be responsibilities you track.
- **Unassigned bonus chores** anyone in the family can grab.
- **A week of calendar events** — soccer practice, pizza night, a dentist visit,
  a trip to Grandma's, and more.

Because it's a shared public sandbox, a few things are switched off: uploading
files, installing custom widgets, and connecting your own Google/Apple accounts
are disabled, and the whole dashboard resets to its starting state every few hours.

## Run your own demo

Demo mode is built into HomeGlow — the hosted demo is just a normal install with
one setting flipped. To spin up your own throwaway showcase (for a fair, a
storefront, or just to show family), set this on the **backend**:

```env
DEMO_MODE=true
```

With Docker Compose:

```yaml
services:
  backend:
    image: ghcr.io/jherforth/homeglow-backend:latest
    environment:
      - DEMO_MODE=true
```

⚠️ **Don't use this for your real dashboard.** Demo mode keeps everything in
memory, so **all data is erased when the container stops** — it's meant to be
disposable.

## Learn more

- 📖 Full walkthrough (what's seeded, what's blocked, how the reset works):
  [Demo Mode guide](https://github.com/jherforth/HomeGlow/blob/main/docs/guides/demo-mode.md)
- ⚙️ [Configuration reference](https://github.com/jherforth/HomeGlow/blob/main/docs/reference/configuration.md)
- 🏠 [Installing HomeGlow for real](Installing)

---

Questions? Join us on [Discord](https://discord.gg/wFJEna8AdC) or open an issue on
[GitHub](https://github.com/jherforth/HomeGlow/issues).
