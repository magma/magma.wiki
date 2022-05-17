### :warning: The following workflow is a opinionated setup procedure for MacOS. It is advisable to look at the [Contributing Code](Contributing-Code#development-environment) section of the documentation as well as the [Prerequisites](https://docs.magmacore.org/docs/next/basics/prerequisites) and [Quick Start Guide](https://docs.magmacore.org/docs/next/basics/quick_start_guide) as well.

## Set up development environment

Part of setting up the development environment involves updating your [shell rc files](https://superuser.com/questions/183870/difference-between-bashrc-and-bash-profile#183980). When we say "add to your shell rc file", if you don't know what that means, then [add it to your `~/.bash_profile`](https://joshstaiger.org/archives/2005/07/bash_profile_vs.html) (or `~/.zshrc` if you're using zsh).

Note: this guide assumes you have access to an IntelliJ Ultimate Edition license. The majority of the functionality should still work without the license. Also, plenty of Magma developers use VS Code, and a minority also use other IDEs.

### Howto

1. [Import](https://support.google.com/chrome/answer/96816?hl=en) @hcgatewood's Google Chrome bookmarks: [bookmarks-hcgatewood.html](https://www.dropbox.com/s/rvhcofsrkpvkbfm/bookmarks-hcgatewood.html?dl=0). These bookmarks provide a starting point for accessing resources across the Magma ecosystem.
2. Add the following to your shell rc file, then restart your terminal

    ```bash
    # MAGMA_ROOT denotes the root of the Magma repo
    export MAGMA_ROOT=~/magma

    # noti sends notification based on previous command success/fail
    # Default sound is "default"
    function noti() {
        if [[ $? = 0 ]] ; then
            title="✅" ; sound="ping"
        else
            title="❌" ; sound="basso"
        fi
        terminal-notifier -title "$title" -message "Finished at $(date +%X)" -sound "$sound"
    }
    ```

3. Install the [Homebrew package manager](https://brew.sh/)
4. Install [terminal-notifier](https://github.com/julienXX/terminal-notifier) via `brew install terminal-notifier`
5. Install [IntelliJ Ultimate Edition](https://www.jetbrains.com/idea/) via `brew install --cask intellij-idea`
6. [Import](https://www.jetbrains.com/help/idea/sharing-your-ide-settings.html#import-export-settings) @hcgatewood's IntelliJ settings: [intellij-hcgatewood.zip](https://www.dropbox.com/s/2i38wrfrfhjyicz/intellij-hcgatewood.zip?dl=0)
7. Clone the [Magma repository](https://github.com/magma/magma) via `git clone git@github.com:magma/magma.git ${MAGMA_ROOT}`

## Install Magma locally

Install Magma locally and get everything running.

### Howto

1. Follow the [prerequisites guide](https://magma.github.io/magma/docs/next/basics/prerequisites) and install all development tools, up to but not including the "Build/Deploy Tooling" section
2. (Optional) If you opt to use IntelliJ IDEA as your local IDE, follow the instructions in the [Set up IntelliJ](#set-up-intellij) section below before you proceed
3. Run all Orc8r tests
    1. Via Docker build script: `cd ${MAGMA_ROOT}/orc8r/cloud/docker && ./build.py -t ; noti`
    2. [Via IntelliJ](https://magma.github.io/magma/docs/orc8r/dev_testing#testing-tips)
4. (Optional) If you opt to use VSCode for AGW development as your local IDE, follow the instructions in (./contribute_vscode.md) before you proceed
5. Follow the [quick start guide](https://magma.github.io/magma/docs/next/basics/quick_start_guide) to get an AGW and Orc8r instance running on your dev machine
6. Visit the local [Swagger UI](https://swagger.io/tools/swagger-ui/) view of our REST API (URL is in @hcgatewood's Google Chrome bookmarks) and [list the set of managed networks](https://localhost:9443/apidocs/v1/#/Networks/get_networks) -- there should be one named "test"
    - You will need to toggle a Google Chrome preference to [allow insecure localhost](https://superuser.com/questions/772762/how-can-i-disable-security-checks-for-localhost)

Note: remember to periodically call `docker system prune` to clear outdated Docker artifacts from your dev machine.
