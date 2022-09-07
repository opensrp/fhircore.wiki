# Releases

As part of integrating Continuous Delivery(CD) into the development lifecycle, CI has been set up to trigger release APK generation. 

The configuration requires the tag to :
* Have a _prefix_ in the format `v[0-9]+.[0-9]+.[0-9]+[0-9a-zA-Z.-]+` 
* Followed by the specific product flavor name _e.g. quest, g6pd, ecbis e.t.c_ 
* One can then add a suitable _suffix_ depending on the release e.g. `-alpha`, `-rc`, `-beta` e.t.c

Thus the following are all valid tags that will trigger the generation of a release APK 
> - v1.2.0-quest
> - v1.2.0-quest-alpha
> - v1.2.0-g6pd-beta
> - v1.2.0-quest-rc1

**Note:** e.g. when creating a tag for the _quest version 1.2.0_, use the command:  <br/><br/> `git tag -a v1.2.0-quest -s  && git push origin v1.2.0-quest` <br/><br/> When you run the command, you will be prompted to _add a message_. The message should be of the format: 

| Template                                                       | Sample                                                                                                            |
|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| <pre> TITLE <br/> - Release note 1<br/> - Release note 2</pre> | <pre> BETA RELEASE <br/> - Adds Login by PIN functionality <br/> - Fixes sync bug causing crash on install </pre> |

**Note:** For convention, the TITLE should be _Capitalized_.

## Deleting a tag
Sometimes you may want to delete a tag e.g. if you push an incorrect tag, need to update the tag message e.t.c <br/>
To achieve this in the case of deleting the v1.2.0-quest tag run the command: <br/><br/> `git push --delete origin v1.2.0-quest && git tag --delete v1.2.0-quest`

**NB:** Check out the [README.md](https://github.com/opensrp/fhircore/tree/main/android#keystore-credentials) documentation on _How to set up your Keystore_
