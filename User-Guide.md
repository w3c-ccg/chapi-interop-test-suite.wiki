>This user guide is intended to provide all the necessary information in order to run the chapi-interop-test-suite successfully.

# Installation
### Setup machine
- Install the latest version of nodejs and npm on your machine.
    - Nodejs and npm [installation guide](https://www.jcchouinard.com/install-node-and-npm/)

- Make sure Git is also installed.
    - Git [installation guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

- Google Chrome
    - Download [here](https://www.google.com/chrome/)

### Clone repository from Github



To clone the repository on your local machine:
- Navigate to https://github.com/digitalbazaar/chapi-interop-test-suite
- Click the Code button and copy the SSH or HTTPS URL
- Open terminal and change the current working directory to where you want to clone it and
- Type `git clone` and then paste the URL you copied earlier. Then press enter.

    ```js
    $ git clone git@github.com:digitalbazaar/chapi-interop-test-suite.git
    ```

# Run tests locally
- To run the tests on your local machine
  - Change directory to the folder that you created for hosting the repository locally
  and open the folder using a code editor.
    ```js
      $ cd chapi-interop-test-suite
    ```
  - Next `npm install` in the root of the project and then run `npm test`
    ```js
    // Installs dependencies in the local node_modules folder
    $ npm install

    // runs test
    $ npm test
    ```
  - If the `npm test` script runs successfully, you will see a chrome browser open and automated tests will begin running.

- By default tests are run for all vendors for all scenarios. This is in the `tests.conf.js` file
    - There are currently two scenarios that are available in the test suite
      - US Permanent Resident Card (2020-05-07-dhs-prc)
          > This demonstrates the issuance and verification of a Permanent Resident Card
      - Certified Mill Test Report (2020-05-07-dhs-cmtr)
          > This demonstrates the issuance and verification of a Certified Mill Test Report
      - More information about the resources and the verifiable credentials for the two scenarios can be found in the `README.md` file.
    - You may specify which scenarios are run by adding or removing scenarios by their ID `2020-05-07-dhs-prc` or `2020-05-07-dhs-cmtr`. For example, in the following image `2020-05-07-dhs-prc` has been specified. ![](https://github.com/digitalbazaar/chapi-interop-test-suite/blob/add-doc-assets/assets/screenshot-1.png?raw=true)

  - You may also run scenarios for specific vendors. To run tests for specific vendors replace the “all” parameter with an array that contains a list of keys corresponding to the vendors for example ![](https://github.com/digitalbazaar/chapi-interop-test-suite/blob/add-doc-assets/assets/screenshot-2.png?raw=true)
      - walletVendors: [‘digitalbazaar’]
      - issuerVendors: [‘transmute’]
      - verifierVendors: [‘transmute’] 
  - Then run `npm test` in your terminal.

# Troubleshooting

If you see a `502 Bad GateWay` error on the browser, it simply means that the server for that site is down.

# Support for new vendor

- The vendors folder in the project contains the vendors and information about what verifier/issuer/wallet they support.
    - Navigate to the vendors folder.
![](https://github.com/digitalbazaar/chapi-interop-test-suite/blob/add-doc-assets/assets/screenshot-3.png?raw=true)

    - Create a new subfolder for your vendor. You may clone an existing vendor as a template and modify the contents as required
    - Create an `index.js` and `constants.js` file. You may optionally create an issuer.js, verifier.js and wallet.js based on your needs.
![](https://github.com/digitalbazaar/chapi-interop-test-suite/blob/add-doc-assets/assets/screenshot-4.png?raw=true) 
    - Within the Index.js file you may modify the properties such as the meta.key and name with values appropriate for your vendor. Then include the supported flows for each of them like in the following image.
![](https://github.com/digitalbazaar/chapi-interop-test-suite/blob/add-doc-assets/assets/screenshot-5.png?raw=true)
    - Within the constants.js file modify the wallet, issuer and verifier URLs for the testing scenarios as needed to match your requirements. Note: didv1 and didkey are the only didMethods currently supported.
![](https://github.com/digitalbazaar/chapi-interop-test-suite/blob/add-doc-assets/assets/screenshot-6.png?raw=true)
    - Navigate to wallet or issuer or verifier.js files depending on whichever ones you support. 
      - You’ll see some public APIs (eg. getUrl, issue, authenticate, verify, finish etc) which will remain the same for all vendors.
      - You’ll only need to update the web driver code by adjusting the selectors for components based on your UIs and adding helper functions if necessary.

# Test Report
- To generate a test report, run `npm run report` in the terminal. A reports folder will be generated  which contains the generated pages.
![](https://github.com/digitalbazaar/chapi-interop-test-suite/blob/add-doc-assets/assets/screenshot-7.png?raw=true)

- Navigate to the `mochawesome-report` folder and open the index.html file in a web browser. This will contain the report summary.
![](https://github.com/digitalbazaar/chapi-interop-test-suite/blob/add-doc-assets/assets/screenshot-8.png?raw=true)

- Click on a test case scenario to expand the section. This will provide content such as a description as well as the session ID and screenshots.
![](https://github.com/digitalbazaar/chapi-interop-test-suite/blob/add-doc-assets/assets/screenshot-9.png?raw=true) 
