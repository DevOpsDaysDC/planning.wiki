# Website

http://www.devopsdays.org/events/2016-washington-dc/

Lead: Mark Cornick (@markcornick)

## What's live on the site now

* [Welcome/front page](http://www.devopsdays.org/events/2015-washington-dc/) - where, when, brief blurb
* [Location information](http://www.devopsdays.org/events/2015-washington-dc/location) - map, transit advice, link to USPTO's directions page
* [Contact page](http://www.devopsdays.org/events/2015-washington-dc/contact) - links to organizer sites/twitters, feed of DevOpsDaysDC twitter
* [Code of conduct](http://www.devopsdays.org/events/2015-washington-dc/conduct) - standard DevOpsDays "don't be a jerk" policy
* [Logo](http://www.devopsdays.org/events/2015-washington-dc/logo.png)


## What isn't there yet

* [CFP page](https://devopsdaysdc2015.busyconf.com/proposals/new)
* [Registration](https://devopsdaysdc2015.busyconf.com/bookings/new)
* [Sponsorship information](http://www.devopsdays.org/events/2015-washington-dc/sponsor) - matrix of options, what we do and don't offer sponsors, etc.
* [Sponsor Logos](http://www.devopsdays.org/events/2015-washington-dc/)
* More content throughout

## How to update

Generally, just let Mark know what needs to change and he'll do it. If he's unavailable or you would like to do it yourself, read on:

The devopsdays.org website code is on GitHub. We make changes in our own fork: https://github.com/DevOpsDaysDC/devopsdays-webby and make pull requests upstream; they merge and rebuild the live site. The site uses a tool called Webby which appears to be abandonware; it seems to work best with Ruby 1.8.7. I suggest using Vagrant; there is a Vagrantfile included which works reasonably well (although it's set up to work with Parallels, so if you have VMware or Virtualbox you'll need to edit appropriately.) Ask Nathen for access to the devopsdays-webby repo if you need it.
