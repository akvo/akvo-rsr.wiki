## RSR Development Output Process

[[/images/rsr_product_management_output_process.png]]

1. Check the outstanding issues in the [RSR Github Repository](https://github.com/akvo/akvo-rsr/issues).

2. Check also the [upcoming milestone](https://github.com/akvo/akvo-rsr/milestones) to see what has been prioritised.

3. First tackle any issues that have been assigned to you.

4. If you have no issues assigned to you, then select from the current milestone.

5. Determine if the issue is referring to a bug or a feature request.

6. If it's a feature request check also the [Product Design Github Repository](https://github.com/akvo/akvo-product-design/issues) to discover further information about the request.

7. Assign yourself to the Product Design issue as well.

8. Create a feature branch using the pattern **1234-issuename**.

9. Start working on the issue and write some code to resolve it.

10. Check if the code you have written resolves the issue.

11. Create a commit to push your code to Github.

12. Create a Pull Request to merge your code into the Develop branch.

13. Ask a colleague to perform a code check on your work to ensure that the problem is resolved and the solution makes sense.

14. If the code is good and the problem is resolved then the process can continue. If not, then further coding is needed.

15. Merge the pull request that then rebuilds http://test.rsr.akvo.org with the new codebase in Develop.

16. Check the merged code on Test to ensure that the new set of code is working correctly.

17. If the new code has broken or affected any existing functionality, then more coding to resolve those issues is needed.

18. Once all the merged code si verified, delete the feature branch as it is no longer needed.

19. Add a simple test plan to the Github issue to assist the team with identifying how the feature works and how to test it.

20. Close the Github issue(s).

21. Update the [Trello User Stories Board](https://trello.com/b/ttv77ac1/rsr-user-stories) by marking any realised stories as Live.


An editable copy of this diagram is available [here](https://raw.githubusercontent.com/wiki/akvo/akvo-rsr/images/rsr_product_management_output_process.gliffy). This can be edited using [Gliffy](http://gliffy.com).