# Teams and structure

## Magma maintainers

### Magma technical leads

Magma technical leads are an informal subset of the Magma maintainers, organized to provide an entry point for each top-level component during the development process.

The [list of current Magma maintainers is available on Github](https://github.com/orgs/magma/teams/repo-magma-maintain/members).

#### Component technical leads

| Component                          | GitHub     | Email              | Slack (displayname) |
|------------------------------------|------------|--------------------|---------------------|
| AGW (3GPP)                         | ulaskozat  | kozat@fb.com       | Ulas Kozat          |
| Datapath                           | pshelar    | pbshelar@fb.com    | pravin              |
| FeG (federation, core integration) | uri200     | obatalla@fb.com    | Oriol Batalla       |
| Orc8r                              | hcgatewood | hcgatewood@fb.com  | Hunter Gatewood     |
| NMS                                | andreilee  | andreilee@fb.com   | Andrei Lee          |
| CI                                 | tmdzk      | timdzik@fb.com     | Tim                 |

### Magma codeowners and approvers

Magma codeowners support a particular part of the project, as well as the Magma Core Foundation, as voting members of the Magma project's governance.

Code ownership is maintained within the [CODEOWNERS file](https://github.com/magma/magma/blob/master/CODEOWNERS).
The [list of current `approvers-*` teams and their members is also available on Github](https://github.com/orgs/magma/teams/?query=approvers).

#### Becoming a codeowner

To become a codeowner, send a message in the `#governance-codeowners` channel saying "I'd like to be considered as a Magma codeowner for component XXX".

From there, an existing codeowner will shepherd the request. This will proceed through the following steps:

- An existing codeowner will need to initiate your nomination.
- Your nomination will be voted on, and needs to receive a majority vote from the current codeowners.

#### Desired qualities of a codeowner

In order to receive a nomination, the project requests the following qualities in relation to the Magma project, with example ways to fulfill them:

- Solid contributions history (example: 7+ PRs merged)
- Solid code review history (example: 10+ code reviews)
- Demonstrated ownership of particular component (example: contributions and code review for *sessiond* service)
- Demonstrated technical leadership of particular component (example: driving component design/evolution during code review, and/or through writing 1+ design docs)

Please note that this set of qualities is not an exact requirement -- if you're interested in supporting the project as a codeowner, please reach out! We'd love to work with you, and work on a path toward you becoming a Magma codeowner.


#### Kick off a Codeowner vote
> This item is for Magma maintainers only

All codeowner votes take place in the private Slack channel #governance-codeowners-private . Each vote will need at least half (rounded up) the number of existing maintainers to go through. The number of existing maintainers corresponds to the number of members in [repo-magma-maintain](https://github.com/orgs/magma/teams/repo-magma-maintain/discussions). 

To kick off a vote, go to #governance-codeowners-private and type `/decide` and press enter. The following fields should be filled out.
* "Title/question": This should be of the form "Add <Slack handle> (GH: @<Github handle>) to approvers-<team to be added>". 
* "Description": This should include the nomination blurb presented by an existing codeowner or the nominee in #governance-codeowners. The blurb should include links to indicate contribution history. Additionally, it is often useful to indicate whether the nominee is already a Magma maintainer or not.
* "Option": There should be 3 options: 'Yes', 'Abstain', and 'No'. 
* "Close voting in…": Set this to 1 week
* "Minimum approval": Set to the number of maintainers divided by 2.

**IMPORTANT** If the vote goes through, make sure to update [repo-magma-maintain](https://github.com/orgs/magma/teams/repo-magma-maintain/discussions)

#### Codowners

| GitHub           | Email                                  | Slack (displayname)      |
| ---------------- | -------------------------------------- | ------------------------ |
| 119Vik           | vitalii@freedomfi.com                  | Vitalii Kostenko         |
| aharonnovo       |                                        |
| amarpad          | amarpad@gmail.com                      | Amar Padmanabhan         |
| andreilee        | andreilee@fb.com                       | Andrei Lee               |
| ardzoht          | alexrod@fb.com                         | Alex Rodriguez           |
| arunuke          | arunt@fb.com                           | Arun Thulasi             |
| electronjoe      | smoeller@fb.com                        | Scott Moeller            |
| emakeev          | evgeniym@fb.com                        | emak                     |
| HannaFar         | hfarag@fb.com                          | Hanna Farag              |
| hcgatewood       | hcgatewood@fb.com                      | Hunter Gatewood(FB)      |
| koolzz           | koolzz@fb.com                          | Nick Yurchenko           |
| lionelgo         | lionel.gauthier@eurecom.fr             | Lionel Gauthier(Eurecom) |
| mattymo          | matt@freedomfi.com                     | Matthew Mosesohn         |
| markjen          | markjen@fb.com                         | Mark Jen                 |
| nstng            | nils.semmelrock@tngtech.com            | Nils Semmelrock          |
| pshelar          | pbshelar@fb.com                        | pravin                   |
| pruthvihebbani   | pruthvi.hebbani@radisys.com            | Pruthvi Hebbani          |
| quentinDERORY    | derory.quentin@gmail.com               | Quentin Derory           |
| rdefosse         | raphael.defosseux@openairinterface.org | Raphael Defosseux(OSA)   |
| rsarwad          | rsarwad@radisys.com                    | Rashmi                   |
| sebathomas       | sebastian.thomas@tngtech.com           | Sebastian Thomas         |
| ssanadhya        | ssanadhya@fb.com                       | Shruti                   |
| themarwhal       | marwhal@fb.com                         | Marie Bremner            |
| tmdzk            | timdzik@fb.com                         | Tim                      |
| ulaskozat        | kozat@fb.com                           | Ulas Kozat               |
| uri200           | obatalla@fb.com                        | Oriol Batalla            |
| VinashakAnkitAman| ankit.aman@radisys.com                 | ANKIT KUMAR AMAN         |
| xbend            | artur.debski@freedomfi.com             | Artur Dębski             |

# Governance bodies and leadership roles

## Technical Steering Committee

## Outreach Committee

