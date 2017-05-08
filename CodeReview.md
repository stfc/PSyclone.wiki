## Guidelines for a PSyclone Code Review

In order to request a code review you must create a pull request on git hub.

 1. Check that branch is up-to-date with master (the pull request should report that the branch can be "merged automatically").  If not, return to developer for them to bring it up-to-date.
 2. py.test must report 0 failures.
 3. Check that any x-failing tests are unaffected by the current Issue. (i.e. should they now pass?)
 4. Use the "Files changed" tab on the pull request to review all code changes. Check that all code modifications are as pythonic as possible, easy to understand and that the code is correct. Comments and requests for changes may be made in-line on the "Files changed" tab. This makes it easier for the developer to see which part of the code is being discussed.
 5. Check that any new/modified code is covered by the test suite (e.g. `py.test --cov-report term-missing --cov dynamo0p3`).
 6. Check that any new/modified code passes pep8 (`py.test --pep8` or just `pep8 <python file>`)
 7. Check that any new/modified code passes pylint, i.e. is free from errors (but see note below) and has a score > 9/10.
 8. Generate documentation (`cd PSyclone/docs; make latexpdf`) and check that it is up-to-date if new functionality has been added in the ticket
 9. Check that the examples work. Consider whether the ticket includes significant new functionality that would benefit from being demonstrated in an example (and if so, whether it is).
 10. If applicable, the reviewer should attempt to build the LFRic model using the version of PSyclone on the development branch. Bear in mind that the LFRic code/build-system might need to be modified in order to actually exercise the new PSyclone features introduced in the branch.

Note that pylint doesn't understand pytest and therefore reports spurious errors of the form:

    "Module 'pytest' has no 'raises' member (no-member)"

these can safely be ignored.

## Merging a branch to master

Once a pull-request has passed code review, the code reviewer should merge the associated branch onto master:

 1. Check-out the most recent version of the branch
 2. Check that all tests pass in this version (sanity check)
 3. Generate psyclone.pdf and update the copy in the top-level directory
 4. Update the changelog in the top-level directory (using the text describing the Issue)
 5. Commit these changes and push branch to github
 6. On the pull-request page on github, request the branch be merged to master
 7. Checkout the latest master branch and check that all tests still pass!
 8. Check that the examples all run OK (`cd PSyclone/examples; ./check_examples`)
 9. Delete the original branch
 10. Close the associated issue 

## Verifying that test kernels/algorithms are actually used in tests

To count the number of times each testkern is used by each of the test algorithms (assuming the latter are all named something like 1*.f90):

    cd test_files/dynamo0p3
    for i in testkern_*.f90; do echo $i; j=`echo $i | sed -e 's/.f90//'`; grep -c $j 1*.f90 | awk 'BEGIN{FS=":"};
    {count+=$2};END{print count}'; done

To count the number of times each test algorithm is actually used in a test:

    cd test_files/dynamo0p3
    for i in 1*.f90; do echo $i; grep -c $i ../../*.py | awk 'BEGIN{FS=":"};{count+=$2};END{print count}'; done

Be aware that, particularly for long filenames, this grep may not work because the name might be broken
over more than one line in the python file.
