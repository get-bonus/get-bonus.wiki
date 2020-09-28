# Get Bonus

The Get Bonus project is an experiment in game design, software
engineering, functional programming, and language runtimes. It is
based on the premise that if you build something that no one has done
before, with high aesthetic standards, then you will discover
something new.

## Programming

In this case, our goal is to build fun, polished playable
console-style video games in the
[Racket programming language](http://racket-lang.org/) while
restricting ourselves to predominantly functional disposition. There
are many hobbyist, experimental, and student video games written in
Racket and function languages generally. Many of these games are not
"console-style" or polished and many take large departures from
admirable functional programming practice in the interest of
expediency. If you are willing to write ugly code, you might as well
write ugly code in C.

The goal of this program is not necessarily to productize games or
develop innovative games, but instead to use video games---hard
real-time embedded systems with tight operating environments---as a
challenge space to program functionally. If we follow existing
functional practices, we predict that performance will suffer and the
games will be unplayable. We consider this a hurdle to overcome in
either the language runtime (by, for example, improving the compiler
and garbage collector) or the programming practice (by, for example,
developing new functional abstractions that admit better compilation.)

We will conduct this project by going through the history of video
games, reimplementing them as we go. This clearly gives us an
advantage in the beginning, because presumably a poorly implemented
Racket version of Pac-Man on modern computers can perform as well as
the Z80 assembly; but it will be a valuable stepping stone as we
discover useful architectural concepts and game components.

## Game Design

This strategy dovetails nicely into the game design goals of the Get
Bonus experiment.

We believe that game design is split between game mechanics and
developer creativity. Game mechanics are rule systems that humans find
satisfying---perhaps because the rules allow them to express their own
creativity. For example, Super Mario Brothers sets up some rules for
you to creatively traverse a level; Final Fantasy gives you a battle
system you can creatively exploit; etc. In contrast, developer
creativity injects the developer's creativity into the game so that
the player can be entertained or "surprised". For example, RPGs
contain complicated stories and cut-scenes that entertain, etc. Most
games combine these two aspects: for example, Super Mario Brothers
contains music and art that express developer creativity and provide
an atmosphere for game-play, as well as particularly designed levels
for that game-play to take place in. Some games focus only on
mechanics: for example, many puzzle, multiplayer, 2D shooter, and
fighting games have developer creativity only as a tiny
embellishment. Etc.

We believe that game mechanics are eternally relevant and
satisfying. The success of the many iterations of Super Mario Brothers
(1, 2, 3, World, All Stars, NSMB DS, NSMB Wii, All Stars Wii, etc.) is
a great example of this.

As we recapitulate video game history, we'd like to make definitive,
reusable implementations of important game mechanics---such as
Mario-style platforming. These implementations will help describe,
maintain, and make available these mechanics for the future.

In particular, it is very unsatisfying when new games with new
developer creativity in them attempt to mimic old mechanics and do so
poorly. For example, many modern platform games do not come close to
the tight, satisfying control Mario had in 1985. We believe this is
due to the expediency present in many development schedules and the
greater enjoyment for developers in exploring developer creativity.

Perhaps after this experiment, game mechanics will be more
standardized so developers can explore their creativity without
sacrificing game mechanics for it.

## Creativity

We are incredibly pessimistic about our own creativity. Yet, games
clearly need some developer creativity to feel right: graphics, music,
level design, etc. We cannot justify spending research resources on
creating such content through traditional means: paying artists,
musicians, and designers. Thus, we will restrict ourselves to using
free resources (such as Creative Commons music and art) as well as
algorithmically created content.

In fact, by using algorithmically created content---in particular,
level design---we can learn more about game design itself. The best
way to demonstrate understanding of something is to teach it to
someone. The stupider that person is, the better a job you must
do. There is nothing stupider than a computer, so procedurally
generated content requires a great understanding of that content.

This will also help ensure that our games are playable by us. Since we
can't pay anyone else to test them and we can't rely on others to be
passionate about them, we must be our own testers. But if they had
static designs---like most games---we would necessarily tire of them
(as video game testers often express remorsefully.) But with
procedural generation, we hope they will retain their excitement
indefinitely.

## Other Benefits of Random Content

XXX infinite games don't need expansions

XXX an infinite SMB would destroy all future platformers unless they
can create compelling creative content (which would be good) or
innovate gameplay (which would also be good), as it stands, new
versions of old game play can be worse and still sell because they
don't need to compete with the old version.

XXX random games make unfair design even more unfair which means that
it must be taken out which means that it can improve game design

XXX random games encourage skill over memorization which encourages
the fun kind of improvement

XXX random games discourage creativity that takes away from the player
because a cut-scene can't "fit" anywhere

XXX a major challenge of random games is giving a believable
consistency. For example, in SMB1, you go down a pipe in 1-1, are
underground in 1-2, etc. But then again, the maps in Castlevania games
are pretty crazy on a global scale (but very sensible locally)

XXX don't need a lot of time... but could be tempting on a
Civilization-just-one-more-turn thing. It would be nice to set a timer
and limit play by day.

## Challenges 

XXX How do create art assets? Doing massive sprite stealing would be
possible but create legal problems (that maybe never matter.) Creating
them by hand requires skills I don't have and don't really want to
get. Could I design a few really simple things---a box, a circle, a
triangle---and then combine them in regular ways either by hand or
algorithmically. It won't look great and there basically be no theme,
but it could be visually appealing, or at least consistent. As far as
generating backgrounds and worlds, there are definitely many
algorithms that could do that and create interesting things.

## From here...

* [[Games to Implement]]
* [[Game Concepts]]

## Resources

* [Some articles about great platformer design](http://www.reddit.com/r/truegaming/comments/icgqo/platformers_and_nostalgia/c236obs)
* [Game playthroughs to jog the memory about what was great about them](http://www.reddit.com/r/gaming/comments/idjo3/mega_playthrough_collection_castlevania_contra/)
* [2D Camera Control Algorithm Analysis](http://www.gamesetwatch.com/2011/10/super_mario_worlds_camera_expl.php?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+gamesetwatch+%28GameSetWatch%29&utm_content=Google+Reader) -- Free Lock, Bottom Lock, Top Lock, Platform Lock
* [Amazing Mega Man Sprite video](http://www.destructoid.com/badass-this-mega-man-zero-sprite-film-is-intense-219349.phtml) -- Look at for awesome attacks 
* [Great discussion of Link to the Past](http://www.1up.com/do/blogEntry?bId=9094196)
* Sequelitis is awesome
** [Castlevania vs Castlevania 2](https://www.youtube.com/watch?v=Aip2aIt0ROM&feature=sh_e_se&list=SL) -- Wastes your time, boring palette, poor planning
** [Mega Man X is the best example of conveyance ever](https://www.youtube.com/watch?v=8FpigqfcvlM&src_vid=ww_PjqYQi5E&annotation_id=annotation_676863&feature=iv) -- Also does a great job by having you and X feel the same
** [Super Castlevania 4 breaks the rules of Castlevania but keeps the form](https://www.youtube.com/watch?v=ww_PjqYQi5E&feature=sh_e_top&list=SL) -- And it doesn't work
* [Good summary of Mega Man game play](http://8bithorse.blogspot.com/2012/02/mega-man-zx-advent.html?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+blogspot%2Fjqoc+%288+Bit+Horse%29)
* [8 Bit Horse summary of Demon's Crest](http://8bithorse.blogspot.com/2010/02/demons-crest.html)
* [What is wrong with Zelda, how to make it good](http://kotaku.com/5885595/zelda-just-keeps-getting-worse-but-it-isnt-beyond-saving)
* [Tutorials of Zelda](http://www.gamasutra.com/blogs/CaryChichester/20120326/167219/Tutorials_of_Zelda_When_Do_Players_Get_to_quotPlayquot.php)
* Tim Rogers is amaaaaazing
** [God Hand video review](https://www.youtube.com/watch?v=t8-ZQV6KqPI&list=UUpU25wScFNqTma3kHOIkwww&index=19&feature=plcp)
** [Dyad](http://vimeo.com/46122336)
** [Videofriction](http://insertcredit.com/2012/11/21/regarding-the-perfect-situational-compound-videofriction/)
** [Gasketball](http://kotaku.com/5972232/why-a-free-ipad-game-is-better-than-every-blockbuster-game-released-in-2012)
* [QR Codes](https://en.wikipedia.org/wiki/Qr_code) [Implementation](http://fukuchi.org/works/qrencode/index.html.en)
* [Ziggurat and smart bombs](http://circletoconfirm.tumblr.com/post/18216288392/ziggurat-post-froth-smartbomb)
* [[http://kotaku.com/5558166/in-praise-of-sticky-friction][In Praise Of Sticky Friction]]
* [What Makes A Game?](http://www.gamasutra.com/view/feature/167418/what_makes_a_game.php)
* [Hard games inspire your life](http://insertcredit.com/2012/04/09/playing-to-win-at-life/)
* [Platformer level generation](http://www.gamasutra.com/view/feature/170049/How_to_Make_Insane_Procedural_Platformer_Levels_.php?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+GamasutraFeatureArticles+%28Gamasutra+Feature+Articles%29)
* Level Design Analysis
** [Castlevania 01-03](http://telebunny.net/toastyblog/2012/08/castlevania-stages-01-03/)
** [Castlevania 04-06](http://telebunny.net/toastyblog/2012/08/2d-castlevania-stages-04-06/)
** [Mega Man](http://telebunny.net/talkingtime/showthread.php?t=12539)
* [Super Ghouls and Ghosts](http://gamasutra.com/blogs/KevinTrepanier/20100129/86407/A_Game_Analysis_Super_Ghoulsn_Ghosts__Or_The_Doublejump_Done_Right.php)
* Jump Analysis
** [SMB3](http://meyermike.com/wp/?p=175) (and read earlier articles
*too, include jumping controls tester)
* Level design
**
*[SMB3](http://www.significant-bits.com/super-mario-bros-3-level-design-lessons)
* [Pure Gameplay](http://www.giantbomb.com/profile/pepsiman/when-games-were-still-just-games-returning-to-the-roots/46-58643/)
* [Bad Game Design](http://www.designersnotebook.com/Design_Resources/No_Twinkie_Database/no_twinkie_database.htm)
* [Enemy Attack Patterns](http://rpgmaker.net/articles/698/)
* [Platformer Design Tips](http://devmag.org.za/2011/01/18/11-tips-for-making-a-fun-platformer/)
** [More](http://devmag.org.za/2012/07/19/13-more-tips-for-making-a-fun-platformer/)
* [Chemistry of Game Design](http://www.gamasutra.com/view/feature/1524/the_chemistry_of_game_design.php)
* [Fighting Games](http://insertcredit.com/2013/01/14/the-educated-gentlepersons-fighting-game-primer/)
* [Metroidvania](http://subtractivedesign.blogspot.com/2013/01/guide-to-making-metroidvania-style.html?spref=tw)

## Programming

* [Raincat - Haskell game](http://raincat.bysusanlin.com/)
* [2D Platformer programming](http://higherorderfun.com/blog/2012/05/20/the-guide-to-implementing-2d-platformers/)
* [Tile Based Games](http://www.tonypa.pri.ee/tbw/start.html)
* [2D Vision](http://simblob.blogspot.com/2012/07/2d-visibility.html)
* [2D lighting on sprites](http://robotloveskitty.tumblr.com/post/33164532086/legend-of-dungeon-dynamic-lighting-on-sprites)
** [More](http://www.mattgreer.org/post/4dynamicLightingShadows)
* [Collision Detection](http://gamedev.tutsplus.com/tutorials/implementation/collision-detection-with-the-separating-axis-theorem/)
* [Palette Generation](http://devmag.org.za/2012/07/29/how-to-choose-colours-procedurally-algorithms/)
* https://kotaku.com/random-generator-spits-out-hilarious-guilty-gear-style-1845135341
