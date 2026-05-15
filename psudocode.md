bow string:

get data for left right and center postions

line called bow string

on game starting up

    create the line called bow string

every frame

    set string positions to left right and center

bow shooting:

when correct input is pressed

    trigger drawing bow string
when released

    trigger release and shoot

draw bow string

    draw is yes

    current projectile is the selected object on draw from position and transform

    projectile forward is the same as transform forward

    center point = projectile transform

    number(with decimals) called wait is speed divided by draw increments

    call draw increments

draw increments

    for loop i = 0. i< draw increments. i increase by 1 every loop.

        if draw is true

            projetime position is a vector 3 going from draw from position to draw to position  with draw increments

            return wait

        else

            i = draw increments

turning
    get camera
    get player input
    call camera locate
        rotate = turn by + or - 90 degrees