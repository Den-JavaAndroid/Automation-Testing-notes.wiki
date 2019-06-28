name: sfdsf AutoTests button
description: sdfsdfs
author: a.surin
version: 1.0
includes: ^runs/view
excludes: 

js:
$(document).ready(function () {
    let config = {
            project_Id: 112,
            jenkins_url: "http://host/jenkins/view/TestRail/job/TestRailRuns/",
            jenkins_triggered_build_url: "http://host/jenkins/view/TestRail/job/TestRailRuns/buildWithParameters",
            jenkins_login: "testrail",
            jenkins_password: "testrail",
            arguments_token: "WIouCAcvNN",
            arguments_runId: uiscripts.context.run.id,
            arguments_env: "",
            arguments_testIds: ""
        }
    ;

    if (uiscripts.context.project.id !== config.project_Id) return;

    let env_select = $('<div class="toolbar content-header-toolbar"><select id="env" class="form-control form-control-tiny form-select"><option>preprod</option><option>qa</option></select></div>');
    let runTestsButton = $('<div id="runTestsButton" class="toolbar content-header-toolbar"><a class="toolbar-button content-header-button button-responsive button-start" href="javascript:void(0)">Run AutoTests in Jenkins</a></div>');

    $("#content-header .content-header-inner").prepend(env_select);
    $("#content-header .content-header-inner").prepend(runTestsButton);

    $("#runTestsButton").click(function () {
        let tests_id_rows = $("tr[class*='row'][id*='row'] td[class='checkbox'] input:checked");
        let ids_array = [];
        for (let i = 0; i < tests_id_rows.length; i++) {
            ids_array.push(tests_id_rows[i].value)
        }
        config.arguments_env = $("#env :selected").text();
        config.arguments_testIds = ids_array.join(",");

        $.get("custom/jenkins_common_insurance.php", config);

        App.Dialogs.message(
            "Запущенны автотесты. Ссылка на Jenkins: " + config.jenkins_url,
            "Confirmation"
        );
        return false;
    });
});