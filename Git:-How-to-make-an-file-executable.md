# Following the below steps:

1. Type the following command to create an empty file:
> =>** touch $filename   **
Replace $filename with the name of your file.
1.  Add the file to Git using the following command:
> => **git add $filename  **
1. Check the current file permission using the following command:
> =>** git ls-files --stage  **

## **This command will display the file mode of your file in the output. If the file mode is not executable, proceed to the next step.**

1. Update the file mode to executable using the following command:
> => **git update-index --chmod=+x $filename  **
This command will update the file mode to executable.
1. Commit the changes to Git using the following command:
> =>** git commit -m "$commit description"**  
Replace $commitdescription with a brief description of the changes you made.
* Push the changes to the remote Git repository using the following command:
> => **git push   **
This command will update the remote repository with the new commits.

Conclusion:
In this guide, we have explained how to make an existing file executable using Git. With these steps, you can easily make any file executable and execute it as a program on your machine.

