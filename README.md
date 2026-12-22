# Wrong Mask

One face, too many accounts. A 90-second browser runner about being logged in as the
wrong person.

Open `index.html` in a browser. There is nothing to install or build.

## The real problem

I work across my own, my clients' and my work accounts on Vercel, Render and GitHub.
Nothing shows which one I'm logged in as, so it's easy to ship as the wrong person.

## How the game shows it

| Game element | The problem | How you solve it |
|---|---|---|
| Gates | Every client needs a different account | Be the animal on the gate, or smash into it |
| "?" above your head | You can't see which account you're using | Remember who you are |
| Robots | AI agents change the login you all share | Jump the masks they throw, or switch back fast |
| Gates that change | Work switches client at the last second | React, and earn double points for a late swap |
| Throwing masks | One login can't be several people at once | Name the account on each job, not on yourself |

The last row is my real fix: [AlterEgo](https://github.com/HarshVMehta/alterego), a
command-line tool that runs each command as the account you name.

## Controls

| Key | First half | Second half |
|---|---|---|
| `←` or `1` | Wear Fox | Throw Fox |
| `↓` or `2` | Wear Bear | Throw Bear |
| `→` or `3` | Wear Owl | Throw Owl |
| `↑` or `Space` | Jump | |

On a phone, tap the buttons, or tap the road to jump.

## Check the rules

Open `index.html#test`. Two bots play the whole game and log the result in the console.
