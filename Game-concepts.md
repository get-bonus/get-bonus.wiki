# Role Reversal and Security System Game

It may be interesting to experiment with taking existing game ideas
and reversing the role of protagonist and antagonist. For example,
Metal Gear is a stealth action game where you---the individual
spy---sneak into a large building protected by numerous guards,
cameras, etc. It would be interesting to take this scenario and
reverse it: you are securing a facility, and someone will sneak
in. This is similar in spirit to a tower defense game, but it would be
much less frenetic. For example, you could place guards and give them
routes. There is a danger in making them too long, because that means
they won't get back in time. You could control challenge in the game
by controlling how many guards could be placed or how reliable they
were (both their senses and their personalities... would they take a
break unexpectedly, for example?) You could place cameras, etc.

The planning stage of the game is obvious and seems like it could be
fun. I think the real problem with this game concept would be the
action stage. What would the player do while the spy was
infiltrating? Would the player get to watch the whole map and know
where the spy was---the enjoyment coming from watching how the scene
plays out? Or, would the player have an active role? For example, they
could dynamically influence the guards by sending them to investigate
areas, etc---this would be an interesting way to control against a
cheap win with an army of guards because there would be information
overload on the player. (I'm imaging that the player has a
security-system-like display with many video boxes for each
guard/camera/etc.) Another way to conceive of the action is for the
player to be able to assume control of any guard and the objective
being that the player must catch the spy... the AI guards will just
monitor and announce things.

If the player has an active role, then one issue is what the challenge
actually is. From the above, it seems like the challenge is dealing
with the information overload. Another way to introduce a challenge is
to have false penetration signals---like random creaking, wind
blowing, rats walking around, etc---so that the player (and the AI)
can never be sure which of the many sounds and signals are actually
from the spy.

I wonder if there are other games where a role-reversal makes sense?

XXX Adversarial platformer where the player launches attacks (lasers,
enemies, razor blades, etc) at the jump man

# 2D Sneaking Game

Since I've just been playing some Metal Gear games, I'm thinking more
about sneaking games, and in particular 2D sneaking games.

Random ideas:

- Octagon; Opaque Serpent; Steel Cog; random save quotes from
  Wikiquotes; LOL
- Don't have bizarre 360 degree view-through walls, instead have an
  accurate cone of vision with a faded (last seen) view of everything
  else, like a roguelike
- Have the ability to hold breath always, so gas rooms are more tense
- Level generation as path generation seems like it should work
- Imagine the world has having two levels: crouching switches between
  them
- Model sound as I've read of in roguelikes
- Game Over if detected
- Disguises
- Hack computers to turn off cameras, revise routes, etc

Example: http://indiegames.com/2012/08/reinventing_stealth_in_2d_with.html

# Training Modes

When I play shmups, my goal is to 1CC the game and get a high
score. Many games have "Training" modes where you can play stages
separately (and their bosses) with customized settings. I've heard
that Ikaruga on the Gamecube allowed you to play pieces of levels and
phases of bosses, but I've never played it.

These systems are pretty inadequate for me because it is hard to
calibrate the settings precisely, the selection are too coarse, and it
is problematic to balance your skill across the whole game.

I think you could use the ideas behind Space Repetition systems (like
Anki) to make this sort of thing better. I'm imagining something where
you set your goal (1CC, high score, n lives, n bombs, n lives per
level, etc.)
[or perhaps it has a pre-set sequence of goals that build on one another.]
And then every time you turn on the game it selects which pieces of
the game you should play---at the level of enemy "waves". As you play,
it grabs many many save states for intermediate points; replacing
older ones with newer ones when you perform better. If you ever break
your goal, you "fail" that wave and it will be rescheduled "soon", but
you will also get waves you've been successful at scheduled again at
some point. In addition, you'd get sequences of waves scheduled as a
bunch so you would actually play through entire levels, bosses, the
game, etc.

For high scoring goals, you'd have to meet your best score from before
or beat it.

I think it would also be important to communicate what success is. I
think you could do this a few ways: first, slow motion replay of what
led up to your death; second, replay of your previous successes;
third, replay of other's successes---either players at the same rank
as you or experts, so you can "see how it is done".

The goal of this is to manage the large task of mastering a
complicated game like this through small training exercises, while
keeping the early levels and complete play skill alive. I find a major
problem in my shmup practice is that I'll practice later levels to the
detriment of earlier ones, or it will take me a LOOOONG time to get
good at early parts so I don't even get to the later ones and enjoy
them, etc. Something like this would be really nice.

The same concept could work in all action games, I think. This might
be an effective way to promote difficult game genres like this to
modern gamers with short attention spans. Naturally meeting each new
kind of goal is very conducive to achievement systems.

2012/02/23 - If you were to do this, I think it would require burning
every genre down to its core... something that you could do in less
than a minute, but that could get harder and harder and more
interesting. If you combined this with incredibly detailed logging,
scoring, and replay saves, I wonder if you could stitch together
longer "perfect" replays. Ideas for kinds of goals for a Super Meat
Boy-like game: get through the level, get through with no deaths, get
through under par time (par time = X% of perfect AI), get some sparkly
on the way. Ideas for kinds of goals for a Mega Man-like game: speed,
destroy everything, pacifism, etc. You could also build a unique level
out of the blocks that the user needs to practice, rather than having
them more disconnected.

# Roguelike Platformers

(XXX Expand)

XXX Fundamental ideas: Fairness, consequences, hunger, skill

XXX Generate the solving input, not the level. Build the level around
it. Have metrics for variable thickness, input speed, delay, etc.

Super Mario 3D Land --- Timer and Dark Mario

# Is a Roguelike JRPG possible?

In certain ways a JRPG goes totally against the premises of a
roguelike because it is based on grinding, a play-it-once story, and
strong avatar progression rather than human progression. Nevertheless,
I like JRPGs but don't want to generate the content that goes with
them. I could imagine generating of a world of X towns and Y dungeons
with Z McGuffins that need to be found in some order. Devoid of a
larger plot, could that be fun?

Alternatively, you could see the enjoyable gameplay of a JRPG to just
be the combat system and have it structured more like an SRPG where
you just go from one fight to the next. The difficulty curve would be
strange because essentially only boss battles are hard in most
JRPGs---FF13 being a slight exception in the beginning of the
game. And you could almost totally remove the progression and exchange
it with a "You have everything, but need to determine how/what to use
against this boss"---kind of like the end game of e.g. FF13 its hard
missions.

Some things I like in JRPGs:

- Town building a la Breath of Fire 2 and Final Fantasy Legend 3
  (airship; which attacks in battle!)

Could you randomly generate a "story" by taking a text file of a book
and unlock pages as you fought battles? You got to read more of Pride
& Prejudice by fighting more battles? Would this be a reason to play
more or a reason to read more or both?

Could you do it with your Google Reader list? Could dialog be Tweets
and Facebook messages? 

# Random Generation Techniques

Generate the player's path, not the level, but then place
obstacles. Thickness of the path (average). Time sensitivity
(obstacles never pass it, they only pass for %)

Generate the state machine (transducer) for an AI---look at RPS
Warrior, look at FF12's Gambit System.

# Going to 11

My favourite games go to 11. I wonder how other games can go to 11?

I think Pac-Man CE DX goes to 11 from normal Pac-Man, provided you
take away some of the player's power.

I think Shatter goes pretty close to 11 relative to Pong and Arkanoid,
but I think it could be worse (better). For example, you could
duplicate the number of balls at a regular rate (maybe every time they
touch your paddle?) And vary the speed slightly to make it fair.

Part of going to 11 is information and visual overload. Bayonetta does
this with its speed and the amount of blood/body-parts/etc on the
screen. CAVE games do this with the number of bullets, numbers,
explosions, etc. I think CAVE does this part of 11 more perfectly than
any other company. But I wonder how you can get this in other games. A
natural way to do it is too make ridiculous explosions with every
contact. (Castlevania games post-SOTN do that a little with the
movement blur behind the main character.)

# Socializing

XXX Always able to say "It sucks" or "It is great". You can pick what
percentile you want to be in the world to direct your training. You
can be a pioneer (new random levels) or only play things that others
find good, etc.

# Arena vs Game

XXX Explain my philosophy

# Panzer Dragoon Ballet

While at the ballet recently, watching the Grand Pas from Paquita, I
was thinking about how you could capture the essence of ballet in a
video game.

Something I really love about Bayonetta is how fluid and dance-like
the actions and animations in that game are, but it is a kind of very
fast and frenetic dancing. In contrast, ballet is much more elegant
and controlled, although there are definitely some fast
parts---especially corps parts and the crowd-pleasing finales of each
little sequence.

I have the following idea: you dance in the center of an arena and
enemies slow come towards you, as you do moves and longer and longer
combos, you target enemies and build energy (a la Dragoon) and then
you unleash the combo by choosing a crowd-pleaser (like fouetté rond
de jambe en tournant) which causes damage & knock-back on the
enemies. This creates a tension between the engulfing enemies and the
desire to build combos. You could even have enemies that required a
minimum amount of damage to hurt at all, plus required combo amounts
for certain pleasers.

One problem in my mind with this system is how to deal with the vast
choreography available. A simple way is to just encode actual ballets
and then it plays more like a rhythm/memorization game where you have
to do certain sequences. That doesn't seem very fun. One problem with
combo systems, is that they should typically be prefix-free or should
at least naturally lead from prefixes to the larger moves. That seems
less possible in ballet. One idea is to have a chording system where
your first button press determines which other sequence you'll do, so
if you start with RT & A, then you'll do one many button sequence,
whereas LT & Y would do another.

# Battle Chess

A Chess game where you got in RPG fights (or Street Fighter fights?)
when you landed in the same spot. You can fight if before or after
moving?

# Progression systems and bite-sized games

One thing that is definitely enjoyable about games is seeing numbers
get higher and gaining the ability to do cooler and crazier
things. This is why the end-game of many JRPGs is so satisfying. This
clearly conflicts with bite-sized game sessions that are basically
disconnected.

One idea I've had (that is briefly mentioned above) is to simply give
the player everything and making the challenges more intense. This
isn't really progression though, it's just power-fantasy.

Another idea is to give the player a random endowment of abilities
that they must make do with. Sometimes this will be really powerful
and other times not. You could even ensure that they don't get the
powers out of order.

A variation of the above is to bolt the progression system on to the
outside of the short session system whereby they accumulate
XP/gold/whatever and get more stuff.

One problem with this is that it imbalances leaderboards/etc against
the new players. One solution is to give access to the greater
abilities, but punish their use. (Or have alternate boards.)

# 2D Demon's Souls

XXX Develop

Top down
Lock on and circle
Independent swings
Shield thickness
Weight and roll
