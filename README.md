info.onScore(tenscore + 10, function () {
    tenscore += 10
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . . . . . . . . . . . . . . . 
        . . . . . . . . . . . . . . . . 
        . . . . . . . . 5 . . . . . . . 
        . . . . . . . 5 5 5 . . . . . . 
        . . . . . . 5 5 5 5 5 . . . . . 
        . . . . . 5 5 5 5 5 5 5 . . . . 
        . . . . . 5 5 5 5 5 5 5 . . . . 
        . . . . . 5 5 5 5 5 5 5 . . . . 
        . . . . . 5 5 5 5 5 5 5 . . . . 
        . . . . . 5 5 5 5 5 5 5 . . . . 
        . . . . . . 5 5 5 5 5 . . . . . 
        . . . . . . 5 5 5 5 5 . . . . . 
        . . . . . . . 5 5 5 . . . . . . 
        . . . . . . . 5 5 5 . . . . . . 
        . . . . . . . . 5 . . . . . . . 
        . . . . . . . . 5 . . . . . . . 
        `, playerSprite, randint(-10, 10), -100)
    projectile.setFlag(SpriteFlag.AutoDestroy, true)
    projectile.setScale(0.5, ScaleAnchor.Middle)
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Player, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeLifeBy(-1)
})
sprites.onDestroyed(SpriteKind.Enemy, function (sprite) {
    enemySprite = sprites.create(img`
        . . . 1 1 1 1 1 1 1 1 1 . . . . 
        . . 1 1 1 1 1 1 1 1 1 1 1 . . . 
        . 1 1 1 1 1 1 1 1 1 1 1 1 1 . . 
        . 1 1 f f f f f f f f f 1 1 . . 
        . 1 1 f f f f f f f f f 1 1 . . 
        . 1 1 f f f f f f f f f 1 1 . . 
        . 1 1 f f f f f f f f f 1 1 . . 
        . 1 1 f f f f f f f f f 1 1 . . 
        . 1 1 f f f f f f f f f 1 1 . . 
        . 1 1 f f f f f f f f f 1 1 . . 
        . 1 1 1 1 1 1 1 1 1 1 1 1 1 . . 
        1 f f f f f f f f f f f f f 1 . 
        1 f f 1 f 1 f 1 f 1 f 1 f f 1 . 
        1 f 1 f 1 f 1 f 1 f 1 f 1 f 1 . 
        1 f f f f f f f f f f f f f 1 . 
        1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 . 
        `, SpriteKind.Enemy)
    enemySprite.follow(playerSprite, randint(20, 60))
    enemySprite.setPosition(randint(0, 150), 9)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
let projectile: Sprite = null
let enemySprite: Sprite = null
let playerSprite: Sprite = null
let tenscore = 0
tenscore = 0
info.setScore(0)
playerSprite = sprites.create(img`
    ....................
    ....................
    ....................
    ....................
    ....................
    .........b..........
    ........b5b.........
    .......b555b........
    ......b55555b.......
    .....b5555555b......
    ....b555555555b.....
    ....b555555555b.....
    ....b5555b5555b.....
    .....b55b.b55b......
    ......bb...bb.......
    ....................
    ....................
    ....................
    ....................
    ....................
    `, SpriteKind.Player)
playerSprite.setPosition(75, 106)
controller.moveSprite(playerSprite, 100, 0)
playerSprite.setStayInScreen(true)
info.setLife(3)
enemySprite = sprites.create(img`
    . . . 1 1 1 1 1 1 1 1 1 . . . . 
    . . 1 1 1 1 1 1 1 1 1 1 1 . . . 
    . 1 1 1 1 1 1 1 1 1 1 1 1 1 . . 
    . 1 1 f f f f f f f f f 1 1 . . 
    . 1 1 f f f f f f f f f 1 1 . . 
    . 1 1 f f f f f f f f f 1 1 . . 
    . 1 1 f f f f f f f f f 1 1 . . 
    . 1 1 f f f f f f f f f 1 1 . . 
    . 1 1 f f f f f f f f f 1 1 . . 
    . 1 1 f f f f f f f f f 1 1 . . 
    . 1 1 1 1 1 1 1 1 1 1 1 1 1 . . 
    1 f f f f f f f f f f f f f 1 . 
    1 f f 1 f 1 f 1 f 1 f 1 f f 1 . 
    1 f 1 f 1 f 1 f 1 f 1 f 1 f 1 . 
    1 f f f f f f f f f f f f f 1 . 
    1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 . 
    `, SpriteKind.Enemy)
enemySprite.follow(playerSprite, 20)
enemySprite.setPosition(randint(0, 200), 9)



> Open this page at [https://rad-null-studios.github.io/UT-Infinite-YELLOW/](https://rad-null-studios.github.io/UT-Infinite-YELLOW/)

## Use as Extension

This repository can be added as an **extension** in MakeCode.

* open [https://arcade.makecode.com/](https://arcade.makecode.com/)
* click on **New Project**
* click on **Extensions** under the gearwheel menu
* search for **https://github.com/rad-null-studios/UT-Infinite-YELLOW** and import

## Edit this project

To edit this repository in MakeCode.

* open [https://arcade.makecode.com/](https://arcade.makecode.com/)
* click on **Import** then click on **Import URL**
* paste **https://github.com/rad-null-studios/UT-Infinite-YELLOW** and click import

#### Metadata (used for search, rendering)

* for PXT/arcade
<script src="https://makecode.com/gh-pages-embed.js"></script><script>makeCodeRender("{{ site.makecode.home_url }}", "{{ site.github.owner_name }}/{{ site.github.repository_name }}");</script>
