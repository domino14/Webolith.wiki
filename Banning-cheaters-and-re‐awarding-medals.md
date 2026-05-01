  Step 1: Deactivate the user in the admin console (mark inactive, don't delete)
                                                                                                                                                                                                
  Step 2: In the Django shell:
                            
```python                                                                                                                                                                    
  from wordwalls.models import Medal, DailyChallengeLeaderboardEntry, DailyChallengeLeaderboard
                                                                                                                                                                                                
  CHEATING_START = '2016-07-18'         
  CHEATER = 'username'                                                                      
                                                                                                                                                                                                
  # Collect affected board IDs BEFORE deleting entries                                                                                                                                          
  affected_board_ids = list(
      DailyChallengeLeaderboardEntry.objects.filter(
          user__username=CHEATER,
          board__challenge__date__gte=CHEATING_START                                                                                                                                            
      ).values_list('board_id', flat=True).distinct()
  )                                                                                                                                                                                             
  print(f"Affected challenges: {len(affected_board_ids)}")

  # Delete CHEATER's medals (all time — account is being banned)                                                                                                                             
  deleted, _ = Medal.objects.filter(user__username=CHEATER).delete()
  print(f"Deleted medals: {deleted}")                                                                                                                                                           
                  
  # Delete leaderboard entries from cheating start date onward                                                                                                                                  
  deleted, _ = DailyChallengeLeaderboardEntry.objects.filter(
      user__username=CHEATER,                                                                                                                                                              
      board__challenge__date__gte=CHEATING_START
  ).delete()                                                                                                                                                                                    
  print(f"Deleted entries: {deleted}")
                                                                                                                                                                                                
  # Mark ONLY those specific challenges for re-award (not all challenges that day)                                                                                                              
  updated = DailyChallengeLeaderboard.objects.filter(
      id__in=affected_board_ids                                                                                                                                                                 
  ).update(medalsAwarded=False)
  print(f"Leaderboards queued for re-award: {updated}")
```                                         
                                                                                                                                                       
  Medals re-award automatically a bit after midnight PST.                