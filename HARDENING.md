<!-- markdownlint-disable -->

# Hardening Report: alexrster--pipelines/v2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **alexrster--pipelines/v2** was hardened automatically. 0 finding(s) were identified and resolved across 1 iteration(s).

7 fix(es) carried forward from the previous harden were not re-applied: the harden agent left the files they point at as upstream has them. They are listed below, and the iteration notes say why.

## Carried Forward, Not Re-applied

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed lib/main.js without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/lib/main.js b/lib/main.js
index 64c7313..45dc761 100644
--- a/lib/main.js
+++ b/lib/main.js
@@ -1,37 +1,37 @@
-"use strict";
-var __awaiter = (this && this.__awaiter) || function (thisArg, _arguments, P, generator) {
-    function adopt(value) { return value instanceof P ? value : new P(function (resolve) { resolve(value); }); }
-    return new (P || (P = Promise))(function (resolve, reject) {
-        function fulfilled(value) { try { step(generator.next(value)); } catch (e) { reject(e); } }
-        function rejected(value) { try { step(generator["throw"](value)); } catch (e) { reject(e); } }
-        function step(result) { result.done ? resolve(result.value) : adopt(result.value).then(fulfilled, rejected); }
-        step((generator = generator.apply(thisArg, _arguments || [])).next());
-    });
-};
-var __importStar = (this && this.__importStar) || function (mod) {
-    if (mod && mod.__esModule) return mod;
-    var result = {};
-    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
-    result["default"] = mod;
-    return result;
-};
-Object.defineProperty(exports, "__esModule", { value: true });
-const core = __importStar(require("@actions/core"));
-const task_parameters_1 = require("./task.parameters");
-const pipeline_runner_1 = require("./pipeline.runner");
-function main() {
-    return __awaiter(this, void 0, void 0, function* () {
-        try {
-            const pipelineRunner = new pipeline_runner_1.PipelineRunner(task_parameters_1.TaskParameters.getTaskParams());
-            core.debug("Starting pipeline runner");
-            yield pipelineRunner.start();
-            core.debug("pipeline runner completed");
-        }
-        catch (error) {
-            const errorMessage = JSON.stringify(error);
-            core.setFailed(`Error: "${error.message}" Details: "${errorMessage}"`);
-        }
-    });
-}
-exports.main = main;
-main();
+"use strict";
+var __awaiter = (this && this.__awaiter) || function (thisArg, _arguments, P, generator) {
+    function adopt(value) { return value instanceof P ? value : new P(function (resolve) { resolve(value); }); }
+    return new (P || (P = Promise))(function (resolve, reject) {
+        function fulfilled(value) { try { step(generator.next(value)); } catch (e) { reject(e); } }
+        function rejected(value) { try { step(generator["throw"](value)); } catch (e) { reject(e); } }
+        function step(result) { result.done ? resolve(result.value) : adopt(result.value).then(fulfilled, rejected); }
+        step((generator = generator.apply(thisArg, _arguments || [])).next());
+    });
+};
+var __importStar = (this && this.__importStar) || function (mod) {
+    if (mod && mod.__esModule) return mod;
+    var result = {};
+    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
+    result["default"] = mod;
+    return result;
+};
+Object.defineProperty(exports, "__esModule", { value: true });
+const core = __importStar(require("@actions/core"));
+const task_parameters_1 = require("./task.parameters");
+const pipeline_runner_1 = require("./pipeline.runner");
+function main() {
+    return __awaiter(this, void 0, void 0, function* () {
+        try {
+            const pipelineRunner = new pipeline_runner_1.PipelineRunner(task_parameters_1.TaskParameters.getTaskParams());
+            core.debug("Starting pipeline runner");
+            yield pipelineRunner.start();
+            core.debug("pipeline runner completed");
+        }
+        catch (error) {
+            const errorMessage = JSON.stringify(error);
+            core.setFailed(`Error: "${error.message}" Details: "${errorMessage}"`);
+        }
+    });
+}
+exports.main = main;
+main();

```

Locations:

- `lib/main.js`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed lib/pipeline.error.js without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/lib/pipeline.error.js b/lib/pipeline.error.js
index 25935ff..86fb406 100644
--- a/lib/pipeline.error.js
+++ b/lib/pipeline.error.js
@@ -1,10 +1,10 @@
-"use strict";
-Object.defineProperty(exports, "__esModule", { value: true });
-class PipelineNotFoundError extends Error {
-    constructor(m) {
-        super(m);
-        // Required to allow use of "instanceof"
-        Object.setPrototypeOf(this, PipelineNotFoundError.prototype);
-    }
-}
-exports.PipelineNotFoundError = PipelineNotFoundError;
+"use strict";
+Object.defineProperty(exports, "__esModule", { value: true });
+class PipelineNotFoundError extends Error {
+    constructor(m) {
+        super(m);
+        // Required to allow use of "instanceof"
+        Object.setPrototypeOf(this, PipelineNotFoundError.prototype);
+    }
+}
+exports.PipelineNotFoundError = PipelineNotFoundError;

```

Locations:

- `lib/pipeline.error.js`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed lib/pipeline.runner.js without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/lib/pipeline.runner.js b/lib/pipeline.runner.js
index d0e59cc..e83157c 100644
--- a/lib/pipeline.runner.js
+++ b/lib/pipeline.runner.js
@@ -1,191 +1,191 @@
-"use strict";
-var __awaiter = (this && this.__awaiter) || function (thisArg, _arguments, P, generator) {
-    function adopt(value) { return value instanceof P ? value : new P(function (resolve) { resolve(value); }); }
-    return new (P || (P = Promise))(function (resolve, reject) {
-        function fulfilled(value) { try { step(generator.next(value)); } catch (e) { reject(e); } }
-        function rejected(value) { try { step(generator["throw"](value)); } catch (e) { reject(e); } }
-        function step(result) { result.done ? resolve(result.value) : adopt(result.value).then(fulfilled, rejected); }
-        step((generator = generator.apply(thisArg, _arguments || [])).next());
-    });
-};
-var __importStar = (this && this.__importStar) || function (mod) {
-    if (mod && mod.__esModule) return mod;
-    var result = {};
-    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
-    result["default"] = mod;
-    return result;
-};
-Object.defineProperty(exports, "__esModule", { value: true });
-const core = __importStar(require("@actions/core"));
-const azdev = __importStar(require("azure-devops-node-api"));
-const task_parameters_1 = require("./task.parameters");
-const pipeline_error_1 = require("./pipeline.error");
-const ReleaseInterfaces = __importStar(require("azure-devops-node-api/interfaces/ReleaseInterfaces"));
-const BuildInterfaces = __importStar(require("azure-devops-node-api/interfaces/BuildInterfaces"));
-const pipeline_helper_1 = require("./util/pipeline.helper");
-const logger_1 = require("./util/logger");
-const url_parser_1 = require("./util/url.parser");
-class PipelineRunner {
-    constructor(taskParameters) {
-        this.repository = pipeline_helper_1.PipelineHelper.processEnv("GITHUB_REPOSITORY");
-        this.branch = pipeline_helper_1.PipelineHelper.processEnv("GITHUB_REF");
-        this.commitId = pipeline_helper_1.PipelineHelper.processEnv("GITHUB_SHA");
-        this.githubRepo = "GitHub";
-        this.taskParameters = taskParameters;
-    }
-    start() {
-        return __awaiter(this, void 0, void 0, function* () {
-            try {
-                var taskParams = task_parameters_1.TaskParameters.getTaskParams();
-                let authHandler = azdev.getPersonalAccessTokenHandler(taskParams.azureDevopsToken);
-                let collectionUrl = url_parser_1.UrlParser.GetCollectionUrlBase(this.taskParameters.azureDevopsProjectUrl);
-                core.info(`Creating connection with Azure DevOps service : "${collectionUrl}"`);
-                let webApi = new azdev.WebApi(collectionUrl, authHandler);
-                core.info("Connection created");
-                let pipelineName = this.taskParameters.azurePipelineName;
-                try {
-                    core.debug(`Triggering Yaml pipeline : "${pipelineName}"`);
-                    yield this.RunYamlPipeline(webApi);
-                }
-                catch (error) {
-                    if (error instanceof pipeline_error_1.PipelineNotFoundError) {
-                        core.debug(`Triggering Designer pipeline : "${pipelineName}"`);
-                        yield this.RunDesignerPipeline(webApi);
-                    }
-                    else {
-                        throw error;
-                    }
-                }
-            }
-            catch (error) {
-                let errorMessage = `${error.message}`;
-                core.setFailed(errorMessage);
-            }
-        });
-    }
-    RunYamlPipeline(webApi) {
-        return __awaiter(this, void 0, void 0, function* () {
-            let projectName = url_parser_1.UrlParser.GetProjectName(this.taskParameters.azureDevopsProjectUrl);
-            let pipelineName = this.taskParameters.azurePipelineName;
-            let buildApi = yield webApi.getBuildApi
... (truncated)
```

Locations:

- `lib/pipeline.runner.js`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed lib/task.parameters.js without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/lib/task.parameters.js b/lib/task.parameters.js
index 56ab17b..f06e153 100644
--- a/lib/task.parameters.js
+++ b/lib/task.parameters.js
@@ -1,37 +1,37 @@
-"use strict";
-var __importStar = (this && this.__importStar) || function (mod) {
-    if (mod && mod.__esModule) return mod;
-    var result = {};
-    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
-    result["default"] = mod;
-    return result;
-};
-Object.defineProperty(exports, "__esModule", { value: true });
-const core = __importStar(require("@actions/core"));
-class TaskParameters {
-    constructor() {
-        this._azureDevopsProjectUrl = core.getInput('azure-devops-project-url', { required: true });
-        this._azurePipelineName = core.getInput('azure-pipeline-name', { required: true });
-        this._azureDevopsToken = core.getInput('azure-devops-token', { required: true });
-        this._azurePipelineVariables = core.getInput('azure-pipeline-variables', { required: false });
-    }
-    static getTaskParams() {
-        if (!this.taskparams) {
-            this.taskparams = new TaskParameters();
-        }
-        return this.taskparams;
-    }
-    get azureDevopsProjectUrl() {
-        return this._azureDevopsProjectUrl;
-    }
-    get azurePipelineName() {
-        return this._azurePipelineName;
-    }
-    get azureDevopsToken() {
-        return this._azureDevopsToken;
-    }
-    get azurePipelineVariables() {
-        return this._azurePipelineVariables;
-    }
-}
-exports.TaskParameters = TaskParameters;
+"use strict";
+var __importStar = (this && this.__importStar) || function (mod) {
+    if (mod && mod.__esModule) return mod;
+    var result = {};
+    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
+    result["default"] = mod;
+    return result;
+};
+Object.defineProperty(exports, "__esModule", { value: true });
+const core = __importStar(require("@actions/core"));
+class TaskParameters {
+    constructor() {
+        this._azureDevopsProjectUrl = core.getInput('azure-devops-project-url', { required: true });
+        this._azurePipelineName = core.getInput('azure-pipeline-name', { required: true });
+        this._azureDevopsToken = core.getInput('azure-devops-token', { required: true });
+        this._azurePipelineVariables = core.getInput('azure-pipeline-variables', { required: false });
+    }
+    static getTaskParams() {
+        if (!this.taskparams) {
+            this.taskparams = new TaskParameters();
+        }
+        return this.taskparams;
+    }
+    get azureDevopsProjectUrl() {
+        return this._azureDevopsProjectUrl;
+    }
+    get azurePipelineName() {
+        return this._azurePipelineName;
+    }
+    get azureDevopsToken() {
+        return this._azureDevopsToken;
+    }
+    get azurePipelineVariables() {
+        return this._azurePipelineVariables;
+    }
+}
+exports.TaskParameters = TaskParameters;

```

Locations:

- `lib/task.parameters.js`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed lib/util/logger.js without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/lib/util/logger.js b/lib/util/logger.js
index 4c9b611..3d284ea 100644
--- a/lib/util/logger.js
+++ b/lib/util/logger.js
@@ -1,37 +1,37 @@
-"use strict";
-var __importStar = (this && this.__importStar) || function (mod) {
-    if (mod && mod.__esModule) return mod;
-    var result = {};
-    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
-    result["default"] = mod;
-    return result;
-};
-Object.defineProperty(exports, "__esModule", { value: true });
-const core = __importStar(require("@actions/core"));
-class Logger {
-    static LogOutputUrl(url) {
-        if (url) {
-            core.setOutput('pipeline-url', url);
-            core.info(`More details on triggered pipeline can be found here : "${url}"`);
-        }
-    }
-    static LogInfo(message) {
-        core.info(message);
-    }
-    static LogPipelineTriggered(pipelineName, projectName) {
-        core.info(`\Pipeline '${pipelineName}' is triggered in project '${projectName}'`);
-    }
-    static LogPipelineObject(object) {
-        core.debug("Pipeline object : " + this.getPrintObject(object));
-    }
-    static LogPipelineTriggerInput(input) {
-        core.debug("Input: " + this.getPrintObject(input));
-    }
-    static LogPipelineTriggerOutput(output) {
-        core.debug("Output: " + this.getPrintObject(output));
-    }
-    static getPrintObject(object) {
-        return JSON.stringify(object, null, 4);
-    }
-}
-exports.Logger = Logger;
+"use strict";
+var __importStar = (this && this.__importStar) || function (mod) {
+    if (mod && mod.__esModule) return mod;
+    var result = {};
+    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
+    result["default"] = mod;
+    return result;
+};
+Object.defineProperty(exports, "__esModule", { value: true });
+const core = __importStar(require("@actions/core"));
+class Logger {
+    static LogOutputUrl(url) {
+        if (url) {
+            core.setOutput('pipeline-url', url);
+            core.info(`More details on triggered pipeline can be found here : "${url}"`);
+        }
+    }
+    static LogInfo(message) {
+        core.info(message);
+    }
+    static LogPipelineTriggered(pipelineName, projectName) {
+        core.info(`\Pipeline '${pipelineName}' is triggered in project '${projectName}'`);
+    }
+    static LogPipelineObject(object) {
+        core.debug("Pipeline object : " + this.getPrintObject(object));
+    }
+    static LogPipelineTriggerInput(input) {
+        core.debug("Input: " + this.getPrintObject(input));
+    }
+    static LogPipelineTriggerOutput(output) {
+        core.debug("Output: " + this.getPrintObject(output));
+    }
+    static getPrintObject(object) {
+        return JSON.stringify(object, null, 4);
+    }
+}
+exports.Logger = Logger;

```

Locations:

- `lib/util/logger.js`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed lib/util/pipeline.helper.js without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/lib/util/pipeline.helper.js b/lib/util/pipeline.helper.js
index 78c77e6..86ff73c 100644
--- a/lib/util/pipeline.helper.js
+++ b/lib/util/pipeline.helper.js
@@ -1,92 +1,92 @@
-"use strict";
-var __importStar = (this && this.__importStar) || function (mod) {
-    if (mod && mod.__esModule) return mod;
-    var result = {};
-    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
-    result["default"] = mod;
-    return result;
-};
-Object.defineProperty(exports, "__esModule", { value: true });
-const BuildInterfaces = __importStar(require("azure-devops-node-api/interfaces/BuildInterfaces"));
-const pipeline_error_1 = require("./../pipeline.error");
-class PipelineHelper {
-    static EnsureValidPipeline(projectName, pipelineName, pipelines) {
-        // If definition not found then Throw Error
-        if (pipelines == null || pipelines.length == 0) {
-            let errorMessage = `Pipeline named "${pipelineName}" not found in project "${projectName}"`;
-            throw new pipeline_error_1.PipelineNotFoundError(errorMessage);
-        }
-        if (pipelines.length > 1) {
-            // If more than 1 definition found, throw ERROR
-            let errorMessage = `More than 1 Pipeline named "${pipelineName}" found in project "${projectName}"`;
-            throw Error(errorMessage);
-        }
-    }
-    static equals(str1, str2) {
-        if (str1 === str2) {
-            return true;
-        }
-        if (str1 === null) {
-            return false;
-        }
-        if (str2 === null) {
-            return false;
-        }
-        return str1.trim().toUpperCase() === str2.trim().toUpperCase();
-    }
-    static processEnv(envVarName) {
-        const variable = process.env[envVarName];
-        if (!variable) {
-            throw new Error(`env.${envVarName} is not set`);
-        }
-        return variable;
-    }
-    ;
-    static isGitHubArtifact(arifact) {
-        if (arifact != null && arifact.type != null && arifact.type.toUpperCase() === "GITHUB") {
-            return true;
-        }
-        return false;
-    }
-    static getErrorAndWarningMessageFromBuildResult(validationResults) {
-        let errorMessage = "";
-        let warningMessage = "";
-        if (validationResults && validationResults.length > 0) {
-            let errors = validationResults.filter((result) => {
-                return result.result === BuildInterfaces.ValidationResult.Error;
-            });
-            if (errors.length > 0) {
-                errorMessage = this._joinValidateResults(errors);
-            }
-            else {
-                warningMessage = this._joinValidateResults(validationResults);
-            }
-        }
-        // Taking into account server errors also which comes not in form of array, like no build queue permissions
-        else if (validationResults) {
-            errorMessage = this._getErrorMessageFromServer(validationResults);
-        }
-        return {
-            errorMessage: errorMessage,
-            warningMessage: warningMessage
-        };
-    }
-    static _joinValidateResults(validateResults) {
-        let resultMessages = validateResults.map((validationResult) => {
-            return validationResult.message;
-        });
-        resultMessages = resultMessages.filter((message) => !!message);
-        return resultMessages.join(",");
-    }
-    static _getErrorMessageFromServer(validationResult) {
-        let errorMessage = "";
-        if (validationResult) {
-            errorMessage = validationResult.message || "";
-        }
-        if (validationResult && validationResult.serverError && errorMessage.length === 0) {
-            errorMessage = validationResult.serverError.message || "";
-        }
-        return errorMessage;
-    }
-}
-exports.PipelineHelper = PipelineHelper;
+"use strict";
+var __importStar = (this && this.__importStar) || function (mod) {
+    if (mod && mod.__esModule) return mo
... (truncated)
```

Locations:

- `lib/util/pipeline.helper.js`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed lib/util/url.parser.js without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/lib/util/url.parser.js b/lib/util/url.parser.js
index 6688ca3..6f1d22e 100644
--- a/lib/util/url.parser.js
+++ b/lib/util/url.parser.js
@@ -1,60 +1,60 @@
-"use strict";
-Object.defineProperty(exports, "__esModule", { value: true });
-class UrlParser {
-    static GetProjectName(projectUrl) {
-        if (this.IsNullOrEmpty(projectUrl)) {
-            throw new Error(this.NullOrEmptyProjectUrl);
-        }
-        try {
-            projectUrl = projectUrl.trim();
-            this.EnsureProjectName(projectUrl);
-            var index = projectUrl.lastIndexOf("/");
-            var projectNamePart = projectUrl.substr(index + 1);
-            var projectName = decodeURI(projectNamePart);
-            if (projectName) {
-                return projectName;
-            }
-            else {
-                throw Error();
-            }
-        }
-        catch (error) {
-            var errorMessage = this.GetUrlParseExceptionMessage(projectUrl);
-            throw new Error(errorMessage);
-        }
-    }
-    static GetCollectionUrlBase(projectUrl) {
-        if (this.IsNullOrEmpty(projectUrl)) {
-            throw new Error(this.NullOrEmptyProjectUrl);
-        }
-        try {
-            projectUrl = projectUrl.trim();
-            var collectionUrl = projectUrl.substr(0, projectUrl.lastIndexOf("/"));
-            if (collectionUrl) {
-                return collectionUrl;
-            }
-            else {
-                throw Error();
-            }
-        }
-        catch (error) {
-            var errorMessage = this.GetUrlParseExceptionMessage(projectUrl);
-            throw new Error(errorMessage);
-        }
-    }
-    static EnsureProjectName(projectUrl) {
-        var index = projectUrl.lastIndexOf("/");
-        if (index == (projectUrl.length - 1)) {
-            throw Error();
-        }
-    }
-    static GetUrlParseExceptionMessage(projectUrl) {
-        let errorMessage = `Failed to parse project url: "${projectUrl}". Specify the valid project url (eg, https://dev.azure.com/organization/project-name or https://server.example.com:8080/tfs/DefaultCollection/project-name)) and try again.`;
-        return errorMessage;
-    }
-    static IsNullOrEmpty(value) {
-        return (!value);
-    }
-}
-exports.UrlParser = UrlParser;
-UrlParser.NullOrEmptyProjectUrl = "Project url is null or empty. Specify the valid project url and try again";
+"use strict";
+Object.defineProperty(exports, "__esModule", { value: true });
+class UrlParser {
+    static GetProjectName(projectUrl) {
+        if (this.IsNullOrEmpty(projectUrl)) {
+            throw new Error(this.NullOrEmptyProjectUrl);
+        }
+        try {
+            projectUrl = projectUrl.trim();
+            this.EnsureProjectName(projectUrl);
+            var index = projectUrl.lastIndexOf("/");
+            var projectNamePart = projectUrl.substr(index + 1);
+            var projectName = decodeURI(projectNamePart);
+            if (projectName) {
+                return projectName;
+            }
+            else {
+                throw Error();
+            }
+        }
+        catch (error) {
+            var errorMessage = this.GetUrlParseExceptionMessage(projectUrl);
+            throw new Error(errorMessage);
+        }
+    }
+    static GetCollectionUrlBase(projectUrl) {
+        if (this.IsNullOrEmpty(projectUrl)) {
+            throw new Error(this.NullOrEmptyProjectUrl);
+        }
+        try {
+            projectUrl = projectUrl.trim();
+            var collectionUrl = projectUrl.substr(0, projectUrl.lastIndexOf("/"));
+            if (collectionUrl) {
+                return collectionUrl;
+            }
+            else {
+                throw Error();
+            }
+        }
+        catch (error) {
+            var errorMessage = this.GetUrlParseExceptionMessage(projectUrl);
+            throw new Error(errorMessage);
+        }
+    }
+    static EnsureProjectName(projectUrl) {
+        var index = projectUrl.lastIndexOf("/");
+        if (index 
... (truncated)
```

Locations:

- `lib/util/url.parser.js`

## Iteration Notes

### Iteration 1

**Notes:**

I checked all 7 'prior-fix' carry-forwards (lib/main.js, pipeline.error.js, pipeline.runner.js, task.parameters.js, util/logger.js, util/pipeline.helper.js, util/url.parser.js). Each earlier patch only changed CRLF line endings to LF. I compared the full pipeline.runner.js patch line by line and the code is the same on both sides. None of them fixed anything security-related, and the current code has no problem left to fix. I made no changes, to avoid line-ending churn. action.yml is a node action with no uses:, run: steps or expressions, so it needs no hardening either.

