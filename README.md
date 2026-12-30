# Rooms

Every coin on Backin has a room in the museum. If a coin names your GitHub account, its room is yours to fill, from here.

> [!NOTE]
> Backin isn't open yet. The robot starts on opening day, and pull requests wait until then.

![A finished room, with its pictures, its before and after, and its door](.github/room.jpg)

*An example: Octo Ghost isn't a real coin.*

## Add something to your room

1. **Connect to your coin on Backin.** Once you finish task 2, a robot opens your folder in [`rooms/`](rooms), named after your coin's address.
2. **Open your folder.** Its page has a link for each thing you can add. The place and the file name are already filled in.
3. **Send your pull request.** The robot reads it within a minute. If it's fine, it goes in, and it shows in the museum. If not, the robot says what to fix.

You never need rights here, and nobody else can touch your room.

## What fits in a room

| What | File | Limits |
|---|---|---|
| A picture for the wall | `pictures/any-name.png` | png, jpg, gif or webp, 250 KB |
| Something new you made | `news/any-name.md` | 20 to 280 characters, with a link, or a picture of the same name next to it |
| Before and after | `before-after/any-name-before.png` and `before-after/any-name-after.png` | Two different pictures, 250 KB each, sent together |
| Your project, explained | `about/about.md` | Three lines: `1.` what it is, `2.` who it's for, `3.` where to start |

Six files at a time, fifty things in a room. See a [finished example](example).

## The rules

- One room at a time: yours.
- You can add. Nothing in a room gets changed, moved or deleted.
- Pictures and plain text only.
- Anything hateful, stolen or dangerous gets taken out by hand. [Report something](../../issues/new?template=report.yml).

## From a terminal

```sh
gh repo fork Backin-fun/rooms --clone && cd rooms
mkdir -p rooms/YOUR_COIN_ADDRESS/pictures
cp ~/my-picture.png rooms/YOUR_COIN_ADDRESS/pictures/
git add . && git commit -m "Hang a picture" && git push
gh pr create --fill
```

## Good to know

**The robot said no.** Fix the file in the same pull request. It looks again by itself.

**The robot didn't answer.** Close the pull request and reopen it. It ignores drafts.

**Your picture is over 250 KB.** Add it from your coin's page on Backin, which makes it smaller for you.

**Your coin names an X account.** Add from your coin's page. The robot saves it here.
