# Lyophilized Drug Dataset

A MongoDB snapshot from May 2022 for the [Lyophilized Drug Explorer](https://github.com/ashwani1310/lyophilized-drug-explorer) dashboard. It lets you run the dashboard without rebuilding the database.

| Collection in `lyohub` | Records | Contents |
|---|---|---|
| `ingredients` | 22,760 | Drug applications from openFDA, matched to DailyMed labels |
| `lyophilized` | 593 | Freeze-dried drugs with their active and inactive ingredients |

## Restore it

With a MongoDB server running locally:

```bash
mongorestore --archive=db.dump --nsInclude='lyohub.*'
```

`pre_install.sh` is the setup script for the original server, and its paths are specific to that machine.

The data comes from [openFDA](https://open.fda.gov/) and [DailyMed](https://dailymed.nlm.nih.gov/dailymed/). It is out of date and is not medical advice.
