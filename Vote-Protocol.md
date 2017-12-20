Voting Generate
 > VOTESET_primarykey_votetype_time (type 1 is basic voting, 2 is keyword voting)

Set Vote name
 > VOTENM_primary_text

--------------------------
* if bascic voting (type 1)
  * Set Voting List
   > VOTELST_primary_1~n_text
  * Start Vote
   > VOTELED_pri


* if keyword voting (type 2)
  * Set keyword
   > VOTEKEY_primary_keyword
  * Start keyword Voting
   > VOTEKS_primary

--------------------
Responses to keywords input by viewers
 > VOTEBAK_primary

Send Result to Client(Game)
* basic voting
 > VOTEEND_primary_result(number)

* keyword voting
 > VOTEEND_primary