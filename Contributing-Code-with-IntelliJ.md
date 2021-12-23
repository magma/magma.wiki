# Developing Magma with IntelliJ

We recommend using [IntelliJ IDEA](https://www.jetbrains.com/idea/) for general Magma development, or [Visual Studio Code](https://code.visualstudio.com/) for a free alternative.

For IntelliJ IDEA, we provide a set of run configurations that support rapidly testing Magma code. See [Testing Tips](https://magma.github.io/magma/docs/orc8r/dev_testing#testing-tips) for more details.

To set up your local IntelliJ environment, perform the following

1. After cloning the Magma repo, open the directory in IntelliJ
2. Ensure the [Go plugin](https://plugins.jetbrains.com/plugin/9568-go) has been installed by going to `Preferences > Plugins > search for the plugin "Go"`
3. [Specify the location of the Go SDK](https://www.jetbrains.com/help/idea/quick-start-guide-goland.html#step-1-open-or-create-a-project) by going to `Preferences > Languages & Frameworks > Go > GOROOT` and selecting the relevant location
4. Create a Go module for the project by going to `Files > Project Structure > Project Settings > Modules > Click on "+" sign in the toolbar > New Module > Next`. When you reach the new module creation page, enter the following information:
    - Module name: `magma`
    - Content root, module file location: full path to your local Magma clone, e.g. `/Users/your_username/magma`

After completing the above steps, restart your IDE and ensure the environment is properly set up

1. Open "Project" on the left toolbar, and display "Project Files". All the files in the root `magma` directory should be displayed *without* a yellow background. This indicates IntelliJ recognizes the files as part of the module.
2. At the top-right corner of your IDE, you should see a drop-down menu showing a list of run configurations for the Magma test suites, with a green triangular button that allows you to run the selected test. Alternatively, when you open your run configurations (`Run > Edit Configurations`), you should see something like the below

![intellij_initial_run_configs](assets/Contributing-Code-with-IntelliJ/intellij_initial_run_configs.png)

You can now run all (Orchestrator) tests in one click.

NOTE: a minority of tests require a running Postgres instance, and will otherwise fail with connection errors. You can use `orc8r/cloud/docker/run.py` to spin up the required test DB.
