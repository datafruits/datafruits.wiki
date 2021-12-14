Here's how to setup the complete datafruits/streampusher stack for local development.

### Datafruits frontend app (the main site)

This is the simplest app to get started, you don't have to setup the streampusher backend to develop against if you don't want to. It will just run against the production streampusher rails API and hotdog lounge chat app.

Use node 14.

`$ nvm install 14`

Install packages.

`$ yarn`

Start server

`$ yarn start`

You can run the server without fastboot if you are experiencing problems with fastboot.

`$ FASTBOOT_DISABLED=true ember s `
