> My IDE gives me an error on this project.
> There's a missing class.

Yes, there is, if you are on `construct/community` branch.
The class `Database` is noted in the `.gitignore`, you can look into this file if you want.
This class is not synced with the repo on GitHub here.

> Why?

The `Database` class is a class that contains nothing but `static final` values.
All these values belong to the MySQL database TTSB is connected to, e.g. the database password and key words for request functions.
I don't want to make these values public, even while the requests cannot do anything harmful to the database except you know someone's user password.