# th_challenge_assets

Hosted binary assets for a technical challenge.

## `oracle.pkl`

The fitted model checkpoint (`oracle`) used by `predict.py` in the main challenge
repository.

It is not committed to the challenge repo (large checkpoint); it is published here
as a GitHub **Release asset** so `predict.py` can fetch it, or rebuild it locally if absent.

Download the latest build:

```bash
wget https://github.com/mbvolkoff/th_challenge_assets/releases/download/model-v1/oracle.pkl -O oracle.pkl
```
