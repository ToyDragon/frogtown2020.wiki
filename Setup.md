Setup involves bringing up some required dependencies, and then modifying your server config to connect to them. I recommend for you to not use Windows for running the server, linux is what I recommend. You can setup [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) on a windows machine for great results.

Once you have the code checked out, you'll need to make a copy of the [example_config.json](https://github.com/ToyDragon/frogtown2020/blob/master/example_config.json) file named "config.json". To start off you'll need to change your "hostname" field to whatever domain you like. I recommend for you to use a domain you actually own (cheap domains cost only a few dollars per year), but for initial setup you can use [some neat tricks](https://www.howtogeek.com/howto/27350/beginner-geek-how-to-edit-your-hosts-file/) to use a domain you don't actually own. Unless you have an SSL cert for your domain, you'll need to set `nohttps` to true.

You should be able to run the server with `npm start`, and connect to it in the browser. You'll see a page letting you know that there are configuration errors with SQL and S3. Shutdown the server, and move on to set up those dependencies.

#### SQL Database

For development it's probably easiest to run an SQL server locally. I recommend you look online for some tutorials if you aren't familiar. The SQL syntax here is pretty vanilla so I imagine it'll work on whatever server you find most convenient. Once your SQL server is up and running you'll need to modify the database fields. The database.passwordFile should be the URI for a text file containing just your SQL database password.

#### S3 Account

[Amazon S3](https://aws.amazon.com/s3/) is a blob storage service that we use to store data files and card images. All together you'll use about 15GB of data, and Amazon only charges about [2 cents/GB/month](https://aws.amazon.com/s3/pricing/) so that shouldn't cost you much. Setup an [Amazon Web Services](https://aws.amazon.com/) account, and create five buckets. I recommend using the naming format "frogtown.version_label.contents". I'm using "apricot" as my version label, feel free to just copy these:
* frogtown.apricot.images.source
* frogtown.apricot.images.compressed.hq
* frogtown.apricot.images.compressed.lq
* frogtown.apricot.setsvgs
* frogtown.apricot.data

These buckets and their contents should be configured to be publicly visible because we'll be directly linking to them from the site and from tabletop simulator. Your "data" bucket will contain files that are served to our clients in a browser, so it will need a permissive CORS policy assigned:
```
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
<CORSRule>
    <AllowedOrigin>*</AllowedOrigin>
    <AllowedMethod>GET</AllowedMethod>
    <AllowedHeader>*</AllowedHeader>
</CORSRule>
</CORSConfiguration>
```

In your config file fill out the "storage" section with your bucket names. The "externalRoot" property should be the base URL for your buckets, it will be different from my default value if your buckets aren't based in us-west-2. Just like with the SQL server, you'll need to specify some files that contain your AWS access information.

#### Verifying services

Restart your server and connect to it in your browser. If there are connectivity errors then you'll see the same error page you did previously.