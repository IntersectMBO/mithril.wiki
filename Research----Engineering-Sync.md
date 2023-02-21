# 2023-02-08
The topic of discussion was incentives. What are the blockers, what is required from engineering and what from research.
Needed from engineering/product:
* Is it feasible to periodically set up a smart contract to get rewards from there? Technically and in terms of perf. i.e. if verifier of that is too expensive (verifying a single signature per user claiming rewards)
    * We will be paying around 2K people. If we assume blocks every 20s, block execution budget of 50ms, and 1ms verification time of signature, we need 40 full blocks. Seems we need 8 minutes of Cardano to pay rewards (assuming full usage of main-net exclusively for mithril rewards… seems optimistic).
    * One line of research is to turn successful signatures into lottery tickets themselves. So basically we are paying 100x more, but paying only 1/100th of the time
* Who handles the funds? -> decision will not come from research. The guess is that the first version will be centralised.
* Do we go with a design of individual smart contracts or and updatable smart contract?
    * One per reward, is easier because we have one function, that checks a particular setting, and marks the person as payed. And maybe a time function that if a lot of time passed, the funds can be unlocked to the next setting.
    * The problem of having updatable by, e.g., taking also the message. And have another function for including funds. This does leave open the issue of who inserts the funds.
    * What happens if the window to get the money is smaller than the time to the next certificate. This can be resolved by having more than one cert active for rewards

There might be a need to have some functionality to push the script forward without needing the money, so that it doesn’t get blocked.
Needed from research:
* [@pyrros.chaidos](https://input-output-rnd.slack.com/team/UQ4289VRU)
, I know I said in the meeting that we’ll start writing down a document with the trade-offs of existing options (one or several smart contracts). But could we do it the other way around? You draft a quick doc explaining the two possibilities, and then we iterate over it. I’m still unsure that I fully understand the different trade-offs. We can start assuming funds are managed centrally.
And some other topics discussed today:
* If we have several aggregators, how do we handle payments? -> Payments are wrt to the message, not wrt the certificate. i.e. you get payed regardless of whether you are in the cert or not.
* One thing that has come up on the CSM, we could use Mithril network to show that the election was valid. However, nothing set in stone.
* To some degree we can use VRF instead of BLS, but this has some downsides on provable security of the system.
* One idea to make signature verification cheaper is to use the proof of possession data transmitted during registration. On the proof of possession we also have the pre-image of the secret key in G1, so maybe DLEQ proof
* Delegation for mithril was discussed with Aggelos and Vangelis. They are more inclined in using delegation only in cardano rather than having this in between, where delegation may happen in mithril but not in Cardano.
Action items:
* [@pyrros.chaidos](https://input-output-rnd.slack.com/team/UQ4289VRU)
, that little draft would be very useful :pray:
* [@Reza](https://input-output-rnd.slack.com/team/U0442V1H9F0)
, maybe we can start figuring out who are the decision makers for the first two points.
    * who will handle the funds? Is it going to be only IOG? The cardano foundation? a combination of the MBO?
    * is it feasible to expect 8 minutes of main-net for rewards payment? I think the answer will be a straight-up no (maybe even 
[@Arnaud](https://input-output-rnd.slack.com/team/U01PBE14X0A)
 can hop in and confirm that).

# 2023-01-25
* Research (in particular 
[@Vangelis Markakis](https://input-output-rnd.slack.com/team/U041EVBSUN5)
), is looking into how much money should be allocated for the system to be stable. We don’t have an estimate of when this will be solved. Research will sync with Aggelos mid next-week.
* The problem of incentives can be divided into two blocks. The first one of which users should be payed and how much (e.g. all signers, only those appearing in the certificate or all eligible signers). And the second problem how do we get these funds and how do we pay them.
* For the former, we may want to do a sync with research soon enough to understand whether there exists any requirements, as for example if we need registration to be public (
[@pyrros.chaidos](https://input-output-rnd.slack.com/team/UQ4289VRU)
, any words on that?)
* For the latter, several options are being considered:
    * Have smart contracts that handle each mithril epoch. Problem is what do we do about the administrative details (e.g. who is in charge of setting them up, taking money that has not been claimed after few months, etc). Governance proposed as a solution
    * Another option is to have single smart contracts to be updatable. A single contract that handles all funds (easier to administrate), but is technically more complex. Again, this has close links with governance.
* How to make mithril ‘sustainable’. Have users of Mithril pay a fee, that is then used to incentivise mithril signers. Seems that a nice setting for paying a fee would be in a light wallet.
Do we need more resources to solve the incentives problem?
* Game theory part should be addressed by what Evangelios is doing.
* Maybe research needs help with the smart contract solution to understand how we could make that work.
Open questions:
* How much do we pay SPOs?
* How do marketise Mithril?
* However, do different users of Mithril have to pay differently? e.g. lightclients, fast boostrapping, or leios have different descriptions of ‘mithril clients’, in certain cases, mithril clients may not have cardano funds altogether.
I think that for these questions we need a follow up meeting. It is also unclear to me who are the right persons to solve it. It seems to me that the decision on whether to make mithril clients pay or not, how much, and how, is not technical, at least not at this stage. I guess that Roy could help us out in figuring out who these people are, but maybe in the meantime (until he is back from leave) 
[@Reza](https://input-output-rnd.slack.com/team/U0442V1H9F0)
 you want to take the lead on this, and set up a follow up meeting with the right people?

Interesting proposal by 
[@Gamze](https://input-output-rnd.slack.com/team/U03JGNEPG1F)
 wrt increasing participation of mithril stake via delegation of Mithril power:
* To increase participation of ‘active stake’, we could rely on delegation. Idea seems attractive, and there is no clear concern. We need to think about what kind of wrong can be done if delegation is performed to the right actors, and whether we can detect it. This could potentially result on a parallel economy for rewards.
* Problem is that this might incentivise ‘lazy’ users into ‘malicious’ users. In the theoretical method ‘lazy’ are the same as ‘malicious’, so it does not affect. However, practically, it might make sense to have a more careful idea.
* Seems reasonable to have some tolerance to potentially make some lazy users malicious.