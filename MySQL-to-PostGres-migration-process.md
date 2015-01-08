Release preparation:
* Set up StatusPage.io notification (Adrian?)
* Release notes (Adrian?)
* Create pull request to merge `release/candidate` into `master` (but don't merge yet) (Daniel/Adrian)

Release process:


1. Shut down Live RSR (Carl)
1. Create MySQL dump, and copy it into `/home/daniel` on live1.live.akvo-ops.org (Carl)
1. Two things:
   * Download MySQL dump and run migration scripts (Daniel)
   * Update provisioning on live systems to ensure PostGres is present and configured correctly (Carl)
1. Upload PostGres dump to `live1.live.akvo-ops.org` `/home/daniel` (Daniel)
1. Load PostGres dump into PostGres DB (Carl)
1. Merge `release/candidate` PR into `master` (Daniel/Adrian)
1. Ensure TeamCity has correctly deployed RSR and that RSR is running (Carl)

After release:
* Complete StatusPage.io incident (Adrian?)
* Smoke test live system? (Ruarcc/Daniel?)