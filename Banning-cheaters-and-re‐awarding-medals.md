- Deactivate the user in the admin console (mark inactive, don't delete)
- In the django shell:

```python
from wordwalls.models import Medal, DailyChallengeLeaderboardEntry, DailyChallengeLeaderboard
from django.utils import timezone

USERNAME = 'AerolithBot'  # change this
CHEATING_START = '2024-08-17'  # change this — date they started cheating

today = timezone.localtime(timezone.now()).date()

# Step 1: Collect affected board IDs BEFORE deleting anything
affected_board_ids = list(
DailyChallengeLeaderboardEntry.objects.filter(
user__username=USERNAME,
board__challenge__date__gte=CHEATING_START
).values_list('board_id', flat=True).distinct()
)
print(f"Affected challenges: {len(affected_board_ids)}")

# Step 2: Delete the cheater's medals
deleted, _ = Medal.objects.filter(user__username=USERNAME).delete()
print(f"Deleted cheater medals: {deleted}")

# Step 3: Delete the cheater's leaderboard entries
deleted, _ = DailyChallengeLeaderboardEntry.objects.filter(
user__username=USERNAME,
board__challenge__date__gte=CHEATING_START
).delete()
print(f"Deleted cheater entries: {deleted}")

# Step 4: Delete ALL medals for affected boards (required — award script uses create not get_or_create)
deleted, _ = Medal.objects.filter(leaderboard_id__in=affected_board_ids).delete()
print(f"Deleted all medals on affected boards: {deleted}")

# Step 5: Mark only those specific boards for re-award
updated = DailyChallengeLeaderboard.objects.filter(
id__in=affected_board_ids
).update(medalsAwarded=False)
print(f"Leaderboards queued for re-award: {updated}")
```

Medals re-award automatically at 8:15 AM UTC (12:15 AM / 1:15 AM Pacific).