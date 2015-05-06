> My IDE gives me an error on this project.
> There's a missing class.

Yes, there is, if you are on a state prior to 7edb14f.
The class `Database` is noted in the `.gitignore`, you can look into this file if you want.
This class is not synced with the repo on GitHub here.

Later than this commit, there is an empty `Database` class.
So, building will work out-of-the-box, but a self-build app cannot use the TTSB Community.

> Why?

The `Database` class is a class that contains nothing but `static final` values.
All these values belong to the MySQL database TTSB is connected to, e.g. the database password and key words for request functions.
I don't want to make these values public, even while the requests cannot do anything harmful to the database except you know someone's user password.