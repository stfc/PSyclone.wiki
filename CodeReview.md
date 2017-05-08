## Guidelines for a PSyclone Code Review

 1. Check that branch is up-to-date with trunk. If not, return to developer for merge.

 2. py.test must report 0 failures.

 3. Check that any x-failing tests are unaffected by the current ticket.

 4. Examine diff of head of branch with most recent revision of trunk with which it has been merged. (To do this in Trac use the "Browse Source" link and navigate to the root of the development branch. Then click "View changes" at the bottom of that page.) Check that all code modifications are as pythonic as possible, easy to understand and that the code is correct.

 5. Generate list of files changed in this ticket (Trac will do this for you if you follow the above guidelines).

 6. Check that any new code is covered by the test suite ({{{py.test --cov-report term-missing --cov ../<modified file>}}})

 7. Check that any new/modified code passes pep8 ({{{py.test --pep8}}} or just {{{pep8 <python file>}}})

 8. Check that any new/modified code passes pylint, i.e. is free from errors (but see note below) and has a score > 9/10.

 9. Generate documentation and check that it is up-to-date if new functionality has been added in the ticket

 10. Check that the examples work. Consider whether the ticket includes significant new functionality that would benefit from being
    demonstrated in an example (and if so, whether it is).

 11. If applicable, the reviewer should attempt to build the LFRic model using the version of PSyclone on the development branch. Bear in mind that the LFRic code/build-system might need to be modified in order to actually exercise the new PSyclone features introduced in the branch.

Note that pylint doesn't understand pytest and therefore reports spurious errors of the form:

    "Module 'pytest' has no 'raises' member (no-member)"

these can safely be ignored.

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

## Merging a branch to trunk

Once a ticket has passed code review, the code reviewer should merge the associated branch onto trunk:

 1. Check-out most recent version of PSyclone trunk

 2. Check that all tests pass in this version of the trunk

 3. Perform an svn merge of the branch onto trunk

 4. Check that all tests still pass!

 5. Check that the examples all run OK

 6. Generate psyclone.pdf and update the copy in the top-level directory

 7. Update the changelog in the top-level directory (using the text describing the ticket)

 8. Commit the changes back to trunk

## Template

    ## Up to date
    Yes
    ## py.test failures
    No
    ## Relevant x-failing tests
    No
    ## Quality of changes

    ## Coverage of changes
    All changes are covered
    ## Code standards (pep8, pyflakes, pylint)

    ## Documentation

    ## Examples

    ## Build and run

    ## Summary

