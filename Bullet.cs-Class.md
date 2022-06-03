# Class Bullet

Bullet class is an object used to create and fire bullets by any object that uses it



    Bullet bullet = new Bullet();
    bullet.sprite = sprite;
    bullet.xPosition = transform.position.x;
    bullet.yPosition = transform.position.y;
    bullet.Rotation = transform.eulerAngles.z;
    bullet.Velocity = Velocity;
    bullet.Create();


### Properties

`sprite` the sprite used to render the bullet

`xPosition` the location the bullet spawns in on the x axis. should be the same as shooter

`yPosition` same as xPosition but on y axis

`Rotation` the direction the bullet faces and fires at, in euler angles

`Velocity` speed the bullet moves at

### Methods

`Create()` using the properties assigned, creates and fires bullet.
