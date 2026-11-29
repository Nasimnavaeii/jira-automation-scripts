/**
 * Jira Project Status & Archive Report Dashboard
 * ScriptRunner REST Endpoint for Jira Data Center / Server
 * 
 * Author: Nasim Navaei (https://github.com/Nasimnavaeii)
 * Version: 4.5
 */

// ================= CONFIGURATION =================
// Add project keys to exclude from the report (e.g. continuous/maintenance projects)
def EXCLUDED_PROJECT_KEYS = ['PROJ1', 'PROJ2'] // Customize for your organization

import com.atlassian.jira.component.ComponentAccessor
import com.atlassian.jira.issue.Issue
import com.onresolve.scriptrunner.runner.rest.common.CustomEndpointDelegate
import groovy.transform.BaseScript

import java.net.URLEncoder
import java.util.Calendar

import jakarta.ws.rs.core.MediaType
import jakarta.ws.rs.core.Response

@BaseScript CustomEndpointDelegate delegate

projectwithdesc(httpMethod: "GET") { queryParams, body ->


    Set<String> excludedProjectKeys = EXCLUDED_PROJECT_KEYS.collect { it.toUpperCase() } as Set<String>

    def delegator = ComponentAccessor.ofBizDelegator
    def projectManager = ComponentAccessor.projectManager
    def issueManager = ComponentAccessor.issueManager
    def changeHistoryManager = ComponentAccessor.getChangeHistoryManager()
    def attachmentManager = ComponentAccessor.attachmentManager
    def versionManager = ComponentAccessor.versionManager
    def customFieldManager = ComponentAccessor.customFieldManager
    def userManager = ComponentAccessor.userManager

    // Derive the public base URL from the incoming request; honors Jira context paths.
    String baseUrl = request?.requestURL?.toString()
        ?.replaceAll("/rest/scriptrunner/latest/custom/.*$", "") ?: ""

    String archivedDashboardUrl =
        "${baseUrl}/rest/scriptrunner/latest/custom/projectwithdesc"

    def sprintCustomField =
        customFieldManager.getCustomFieldObjectsByName("Sprint")?.find()

    long nowMillis = System.currentTimeMillis()
    long thirtyDaysAgoMillis = nowMillis - (30L * 24L * 60L * 60L * 1000L)
    long sevenDaysAgoMillis = nowMillis - (7L * 24L * 60L * 60L * 1000L)

    def esc = { value ->
        String.valueOf(value == null ? "" : value)
            .replace("&", "&amp;")
            .replace("<", "&lt;")
            .replace(">", "&gt;")
            .replace("\"", "&quot;")
            .replace("'", "&#39;")
    }

    def fmtDesc = { String text ->
        if (!text?.trim()) {
            return "<span class='no-desc'>بدون توضیح</span>"
        }

        esc(text.trim())
            .replace("\r\n", "\n")
            .replace("\r", "\n")
            .replace("\n", "<br>")
    }

    def toJalali = { Date gregorianDate ->
        if (!gregorianDate) return "-"

        Calendar cal = Calendar.getInstance()
        cal.setTime(gregorianDate)

        int gy = cal.get(Calendar.YEAR)
        int gm = cal.get(Calendar.MONTH) + 1
        int gd = cal.get(Calendar.DAY_OF_MONTH)

        int[] gDays = [
            0, 31, 59, 90, 120, 151,
            181, 212, 243, 273, 304, 334
        ]

        int jy = (gy > 1600) ? 979 : 0
        gy -= (gy > 1600) ? 1600 : 621
        int gy2 = (gm > 2) ? gy + 1 : gy

        long days =
            (365L * gy) +
            ((int) ((gy2 + 3) / 4)) -
            ((int) ((gy2 + 99) / 100)) +
            ((int) ((gy2 + 399) / 400)) -
            80 + gd + gDays[gm - 1]

        jy += 33 * ((int) (days / 12053))
        days %= 12053
        jy += 4 * ((int) (days / 1461))
        days %= 1461

        if (days > 365) {
            jy += (int) ((days - 1) / 365)
            days = (days - 1) % 365
        }

        int jm = days < 186 ?
            1 + (int) (days / 31) :
            7 + (int) ((days - 186) / 30)

        int jd = 1 + (days < 186 ?
            (int) (days % 31) :
            (int) ((days - 186) % 30))

        String.format("%04d/%02d/%02d", jy, jm, jd)
    }

    Set<String> activeKeys =
        projectManager.projectObjects.collect { it.key }.toSet()

    List<Map> activeProjectsData = []
    List<Map> archivedProjectsData = []

    delegator.findAll("Project").each { gv ->

        String key =
            gv.getString("key") ?:
            gv.getString("originalkey") ?:
            ""

        if (!key || excludedProjectKeys.contains(key.toUpperCase())) {
            return
        }

        Long projectId = gv.getLong("id")
        boolean isArchived = !activeKeys.contains(key)

        String name = gv.getString("name") ?: ""
        String description = gv.getString("description") ?: ""
        String leadKey = gv.getString("lead")

        def leadUser =
            leadKey ? userManager.getUserByKey(leadKey) : null

        String leadName =
            leadUser?.displayName ?: (leadKey ?: "تعیین نشده")

        def projectObj = projectManager.getProjectObj(projectId)

        def categoryObj = projectObj ?
            projectManager.getProjectCategoryForProject(projectObj) : null

        String categoryName =
            categoryObj?.name ?: "بدون دسته‌بندی"

        String createdDateStr = "بدون Issue"
        long sortCreatedTime = 0L
        Date latestIssueUpdate = null

        Map activeSprintsMap = [:]
        List<String> epicPills = []
        List<Map> epicsData = []
        List<Map> documents = []

        int totalEpics = 0
        int completedEpics = 0
        boolean scanFailed = false

        try {
            def issues = delegator.findByAnd(
                "Issue",
                [project: projectId],
                ["created ASC"]
            )

            if (issues) {
                def firstCreated =
                    issues.first().getTimestamp("created")

                if (firstCreated) {
                    Date createdDate =
                        new Date(firstCreated.getTime())

                    createdDateStr = toJalali(createdDate)
                    sortCreatedTime = createdDate.time
                }

                issues.each { issueGv ->
                    try {
                        Date updatedDate =
                            issueGv.getTimestamp("updated")

                        if (updatedDate &&
                            (!latestIssueUpdate ||
                             updatedDate.after(latestIssueUpdate))) {
                            latestIssueUpdate = updatedDate
                        }

                        Issue issueObj =
                            issueManager.getIssueObject(
                                issueGv.getLong("id")
                            )

                        if (!issueObj) {
                            scanFailed = true
                            return
                        }

                        // اپیک‌ها و میزان پیشرفت
                        if (issueObj.issueType?.name
                            ?.equalsIgnoreCase("Epic")) {

                            totalEpics++

                            String statusName =
                                issueObj.status?.name ?: ""

                            boolean completed =
                                statusName.equalsIgnoreCase("Done") ||
                                statusName.equalsIgnoreCase("Closed")

                            if (completed) completedEpics++

                            def dueValue = issueObj.dueDate
                            Date dueDate = dueValue instanceof Date ? dueValue : null
                            Calendar todayCal = Calendar.getInstance()
                            todayCal.set(Calendar.HOUR_OF_DAY, 0)
                            todayCal.set(Calendar.MINUTE, 0)
                            todayCal.set(Calendar.SECOND, 0)
                            todayCal.set(Calendar.MILLISECOND, 0)
                            Date today = todayCal.time
                            boolean isOverdue = dueDate != null && dueDate.before(today) && !completed
                            List<Map> dueDateHistory = []
                            try {
                                changeHistoryManager.getChangeHistories(issueObj)?.each { history ->
                                    history.changeItemBeans?.findAll { item ->
                                        String fieldName = item.field?.toString()
                                        fieldName?.equalsIgnoreCase("duedate") || fieldName?.equalsIgnoreCase("Due Date")
                                    }?.each { item ->
                                        def author = history.authorObject
                                        Date changedAt = history.timePerformed instanceof Date ? history.timePerformed : null
                                        dueDateHistory << [
                                            author: author?.displayName ?: history.authorKey ?: "نامشخص",
                                            changedDate: changedAt ? toJalali(changedAt) : "-",
                                            oldString: item.fromString ?: "بدون تاریخ",
                                            newString: item.toString ?: "بدون تاریخ"
                                        ]
                                    }
                                }
                            } catch (Exception ignored) {}

                            epicsData << [
                                key: issueObj.key ?: "",
                                summary: issueObj.summary ?: "",
                                status: statusName,
                                completed: completed,
                                dueDate: dueDate ? dueDate.format("yyyy-MM-dd") : null,
                                jalaliDueDate: dueDate ? toJalali(dueDate) : null,
                                isOverdue: isOverdue,
                                dueDateHistory: dueDateHistory
                            ]

                            String statusClass = completed ?
                                "epic-closed" : "epic-inprog"

                            epicPills << """
                                <a href="${esc("${baseUrl}/browse/${issueObj.key}")}"
                                   target="_blank"
                                   rel="noopener noreferrer"
                                   class="epic-pill ${statusClass}"
                                   title="وضعیت: ${esc(statusName)} | موعد شمسی: ${esc(dueDate ? toJalali(dueDate) : 'بدون تاریخ')}">
                                    📌 ${esc(issueObj.key)}
                                </a>
                            """
                        }

                        // اسپرینت فعال، فقط برای پروژه‌های فعال
                        if (!isArchived && sprintCustomField) {
                            try {
                                def sprintValue =
                                    sprintCustomField.getValue(issueObj)

                                def addSprint = { sprint ->
                                    if (!sprint) return

                                    String state =
                                        sprint.hasProperty("state") ?
                                            sprint.state?.toString() :
                                            null

                                    if (state != "ACTIVE") return

                                    def sprintId =
                                        sprint.hasProperty("id") ?
                                            sprint.id : null

                                    String sprintName =
                                        sprint.hasProperty("name") ?
                                            sprint.name?.toString() :
                                            "اسپرینت فعال"

                                    def boardId =
                                        sprint.hasProperty("rapidViewId") ?
                                            sprint.rapidViewId :
                                            (sprint.hasProperty("boardId") ?
                                                sprint.boardId : null)

                                    if (sprintId &&
                                        !activeSprintsMap.containsKey(sprintId)) {

                                        activeSprintsMap[sprintId] = [
                                            id     : sprintId,
                                            name   : sprintName,
                                            boardId: boardId
                                        ]
                                    }
                                }

                                if (sprintValue instanceof Collection) {
                                    sprintValue.each { addSprint(it) }
                                } else if (sprintValue) {
                                    addSprint(sprintValue)
                                }
                            } catch (Exception ignored) {}
                        }

                        // مستندات ضمیمه‌شده به Issueها
                        try {
                            attachmentManager
                                .getAttachments(issueObj)
                                .each { att ->

                                String filename =
                                    att.filename ?: ""

                                String lowerFilename =
                                    filename.toLowerCase()

                                boolean isDocument = [
                                    ".pdf", ".docx", ".doc",
                                    ".xlsx", ".xls", ".pptx"
                                ].any {
                                    lowerFilename.endsWith(it)
                                }

                                if (isDocument) {
                                    String encodedFilename =
                                        URLEncoder
                                            .encode(filename, "UTF-8")
                                            .replace("+", "%20")

                                    documents << [
                                        filename: filename,
                                        issueKey: issueObj.key,
                                        url:
                                            "${baseUrl}/secure/attachment/${att.id}/${encodedFilename}"
                                    ]
                                }
                            }
                        } catch (Exception ignored) {}

                    } catch (Exception ignored) {
                        scanFailed = true
                    }
                }

            } else {
                def versions =
                    versionManager.getVersions(projectId)

                if (versions && versions[0]?.releaseDate) {
                    createdDateStr =
                        toJalali(versions[0].releaseDate)

                    sortCreatedTime =
                        versions[0].releaseDate.time
                }
            }

        } catch (Exception ignored) {
            scanFailed = true
        }

        double progressPercent = totalEpics > 0 ?
            ((completedEpics / (double) totalEpics) * 100).round(1) :
            0.0

        String lastUpdateDisplay = isArchived ?
            (latestIssueUpdate ?
                toJalali(latestIssueUpdate) :
                "بدون ثبت تاریخ") :
            (latestIssueUpdate ?
                toJalali(latestIssueUpdate) :
                "در حال جریان")

        String sprintHtml = activeSprintsMap ?
            activeSprintsMap.values().collect { sprint ->

                String sprintUrl = sprint.boardId ?
                    "${baseUrl}/secure/RapidBoard.jspa?rapidView=${sprint.boardId}" :
                    "${baseUrl}/issues/?jql=sprint%20%3D%20${sprint.id}"

                """
                    <a href="${esc(sprintUrl)}"
                       target="_blank"
                       rel="noopener noreferrer"
                       class="sprint-pill">
                        ⚡ ${esc(sprint.name)}
                    </a>
                """
            }.join(" ") :
            "<span class='no-sprint'>بدون اسپرینت</span>"

        boolean archivedUpdatedInLast7Days =
            isArchived &&
            latestIssueUpdate != null &&
            latestIssueUpdate.time >= sevenDaysAgoMillis &&
            latestIssueUpdate.time <= nowMillis

        Map item = [
            key                       : key,
            name                      : name,
            category                  : categoryName,
            description               : description,
            lead                      : leadName,
            createdDate               : createdDateStr,
            sortCreated               : sortCreatedTime,
            lastUpdateDisplay         : lastUpdateDisplay,
            sortUpdated               : latestIssueUpdate?.time ?: 0L,
            isArchived                : isArchived,
            archivedUpdatedInLast7Days:
                archivedUpdatedInLast7Days ? 1 : 0,
            epicsHtml                 : epicPills ?
                epicPills.join(" ") :
                "<span class='no-sprint'>بدون اپیک</span>",
            totalEpics                : totalEpics,
            epicsData                 : epicsData,
            overdueEpicsCount         : epicsData.count { it.isOverdue },
            completedEpics            : completedEpics,
            progress                  : progressPercent,
            scanFailed                : scanFailed,
            documents                 : documents,
            hasSprint                 :
                activeSprintsMap ? 1 : 0,
            sprints                   : activeSprintsMap ?
                activeSprintsMap.values()
                    .collect { it.name }
                    .join(", ") : "",
            sprintsHtml               : sprintHtml,
            hasRecent30               : (
                sortCreatedTime > 0L &&
                sortCreatedTime >= thirtyDaysAgoMillis &&
                sortCreatedTime <= nowMillis
            ) ? 1 : 0
        ]

        if (isArchived) {
            archivedProjectsData << item
        } else {
            activeProjectsData << item
        }
    }

    def categorySortClosure = { a, b ->
        if (a.category == "بدون دسته‌بندی" &&
            b.category != "بدون دسته‌بندی") return 1

        if (a.category != "بدون دسته‌بندی" &&
            b.category == "بدون دسته‌بندی") return -1

        int result =
            a.category.compareToIgnoreCase(b.category)

        result != 0 ?
            result :
            a.name.compareToIgnoreCase(b.name)
    }

    activeProjectsData.sort(categorySortClosure)
    archivedProjectsData.sort(categorySortClosure)

    int activeCount = activeProjectsData.size()
    int archivedCount = archivedProjectsData.size()
    int totalCount = activeCount + archivedCount

    double archiveRate = totalCount > 0 ?
        ((archivedCount / (double) totalCount) * 100).round(1) :
        0.0

    List<String> colors = [
        "#f0f7ff", "#fff7ed", "#f0fdf4", "#fdf2f8",
        "#faf5ff", "#f0fdfa", "#fefce8", "#f5f3ff",
        "#fff1f2", "#f7fee7", "#ecfeff", "#fef9c3"
    ]

    List<Map> allProjects =
        activeProjectsData + archivedProjectsData
    int overdueEpicsTotal = allProjects.sum { (it.overdueEpicsCount ?: 0) as int } ?: 0

    List<String> allCategories =
        allProjects.collect { it.category }.unique().sort()

    List<String> allLeads =
        allProjects.collect { it.lead }.unique().sort()

    Map<String, String> leadToColorMap = [:]
    int colorIndex = 0

    String catOptions = allCategories.collect { category ->
        """
            <option value="${esc(category)}">
                ${esc(category)}
            </option>
        """
    }.join("")

    String leadOptions = allLeads.collect { lead ->
        """
            <option value="${esc(lead)}">
                ${esc(lead)}
            </option>
        """
    }.join("")

    def renderRows = { List<Map> projects, boolean archived ->

        if (!projects) {
            int columnCount = archived ? 10 : 12

            String message = archived ?
                "هیچ پروژه آرشیوشده‌ای وجود ندارد." :
                "هیچ پروژه فعالی یافت نشد."

            return """
                <tr class="empty-row">
                    <td colspan="${columnCount}">
                        ${message}
                    </td>
                </tr>
            """
        }

        StringBuilder rows = new StringBuilder()
        int index = 1

        projects.each { p ->

            if (!leadToColorMap.containsKey(p.lead)) {
                leadToColorMap[p.lead] =
                    colors[colorIndex++ % colors.size()]
            }

            String rowClass =
                archived ? "archived-row" : "active-row"

            String numberClass =
                archived ? "row-num-archived" : "row-num"

            String linkClass =
                archived ? " archived" : ""

            String dateClass =
                p.createdDate == "بدون Issue" ?
                    "date-badge no-issue" :
                    "date-badge"

            String projectUrl =
                esc("${baseUrl}/browse/${p.key}")

            String sprintColumn =
                archived ?
                    "" :
                    "<td>${p.sprintsHtml}</td>"

            String progressCell = ""

            if (!archived) {
                if (p.scanFailed) {
                    progressCell = """
                        <td>
                            <span class="progress-error"
                                  title="خطا در خواندن داده‌ها">
                                خطا در محاسبه
                            </span>
                        </td>
                    """

                } else if (p.totalEpics == 0) {
                    progressCell = """
                        <td>
                            <span class="no-sprint">
                                بدون اپیک
                            </span>
                        </td>
                    """

                } else {
                    progressCell = """
                        <td>
                            <span class="progress-wrap">
                                <span class="progress-bar-bg">
                                    <span class="progress-bar-fill-epic"
                                          style="width:${p.progress}%;"></span>
                                </span>
                                <b>${p.progress}٪</b>
                                <small>
                                    (${p.completedEpics}/${p.totalEpics})
                                </small>
                            </span>
                        </td>
                    """
                }
            }

            String descriptionForSort =
                p.description.replaceAll(/[\r\n]+/, " ")

            String docsCell

            if (p.documents) {
                docsCell = """
                    <button type="button"
                            class="docs-open-btn"
                            onclick="openDocuments(this)"
                            data-documents="${esc(
                                groovy.json.JsonOutput.toJson(p.documents)
                            )}">
                        📎 مستندات (${p.documents.size()})
                    </button>
                """

            } else {
                docsCell =
                    "<span class='no-doc'>بدون مستند</span>"
            }

            rows.append("""
                <tr class="project-row ${rowClass}"
                    data-index="${index++}"
                    data-cat="${esc(p.category)}"
                    data-key="${esc(p.key)}"
                    data-name="${esc(p.name)}"
                    data-lead="${esc(p.lead)}"
                    data-sprint="${esc(p.sprints)}"
                    data-has-sprint="${p.hasSprint}"
                    data-created="${p.sortCreated}"
                    data-updated="${p.sortUpdated}"
                    data-progress="${p.progress}"
                    data-doc-count="${p.documents.size()}"
                    data-overdue="${p.overdueEpicsCount}"
                    data-epics="${esc(groovy.json.JsonOutput.toJson(p.epicsData))}"
                    data-recent30="${p.hasRecent30}"
                    data-archive7="${p.archivedUpdatedInLast7Days}"
                    data-desc="${esc(descriptionForSort)}"
                    style="background-color:${leadToColorMap[p.lead]}">

                    <td class="${numberClass}"></td>

                    <td>
                        <span class="category-badge">
                            ${esc(p.category)}
                        </span>
                    </td>

                    <td>
                        <a href="${projectUrl}"
                           class="project-key-badge${linkClass}">
                            ${esc(p.key)}
                        </a>
                    </td>

                    <td>
                        <a href="${projectUrl}"
                           class="project-title-link${linkClass}">
                            ${esc(p.name)}
                        </a>
                    </td>

                    <td>${esc(p.lead)}</td>

                    ${sprintColumn}

                    <td class="epics-cell">
                        <button type="button" class="docs-open-btn epics-open-btn" onclick="openEpics(this)">
                            📌 اپیک‌ها (${p.totalEpics})
                        </button>
                        ${p.overdueEpicsCount > 0 ? "<span class='overdue-count'>${p.overdueEpicsCount} با تأخیر</span>" : ""}
                    </td>

                    ${progressCell}

                    <td>
                        <span class="${dateClass}">
                            ${esc(p.createdDate)}
                        </span>
                    </td>

                    <td>
                        <span class="date-badge ${archived ?
                            'archived-closed' :
                            'active-running'}">
                            ${esc(p.lastUpdateDisplay)}
                        </span>
                    </td>

                    <td class="desc-cell">
                        ${fmtDesc(p.description)}
                    </td>

                    <td class="docs-cell">
                        ${docsCell}
                    </td>
                </tr>
            """)
        }

        rows.toString()
    }

    String activeRowsHtml =
        renderRows(activeProjectsData, false).toString()

    String archivedRowsHtml =
        renderRows(archivedProjectsData, true).toString()

    String fullHtml = """<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>گزارش وضعیت و آرشیو پروژه‌ها - v4.5</title>

<style>
    * {
        box-sizing: border-box;
    }

    body {
        margin: 24px;
        background: #f4f5f7;
        color: #172b4d;
        direction: rtl;
        font-family: Vazirmatn, IRANSansX, Tahoma, Arial, sans-serif;
        font-size: 13px;
        line-height: 1.5;
    }

    button,
    select,
    table {
        font: inherit;
    }

    /* فیلترهای بالای صفحه */
    .filter-bar {
        display: flex;
        align-items: flex-end;
        flex-wrap: wrap;
        gap: 12px;
        padding: 16px;
        margin-bottom: 18px;
        background: #fff;
        border: 1px solid #dfe1e6;
        border-radius: 10px;
        box-shadow: 0 2px 8px rgba(9, 30, 66, .05);
    }

    .filter-group {
        display: flex;
        flex-direction: column;
        gap: 6px;
        min-width: 150px;
        flex: 1 1 150px;
    }

    .filter-group label {
        font-size: 12px;
        font-weight: 700;
        color: #42526e;
        white-space: nowrap;
    }

    .filter-select {
        width: 100%;
        height: 38px;
        padding: 6px 10px;
        border: 1px solid #c1c7d0;
        border-radius: 7px;
        background: #fafbfc;
        color: #172b4d;
        cursor: pointer;
        outline: none;
    }

    .filter-select:hover {
        border-color: #7a869a;
        background: #fff;
    }

    .filter-select:focus-visible {
        border-color: #0052cc;
        box-shadow: 0 0 0 3px rgba(0, 82, 204, .13);
        background: #fff;
    }

    .filter-help {
        flex-basis: 100%;
        margin: 0;
        color: #6b778c;
        font-size: 11px;
    }

    /* کارت‌های نتیجه؛ دو کارت میانی دکمه هستند */
    .stats-container {
        display: grid;
        grid-template-columns: repeat(5, minmax(0, 1fr));
        gap: 14px;
        margin-bottom: 22px;
    }

    .stat-card {
        min-width: 0;
        min-height: 100px;
        padding: 15px 18px;
        background: #fff;
        border: 1px solid #dfe1e6;
        border-radius: 10px;
        box-shadow: 0 1px 4px rgba(9, 30, 66, .07);
        text-align: right;
        color: inherit;
    }

    .stat-card.is-collapsed {
        background: #f9fafc;
        border-style: dashed;
    }

    .section-toggle {
        display: inline-flex;
        align-items: center;
        gap: 9px;
        margin: 0;
        padding: 4px 2px;
        border-radius: 4px;
        color: inherit;
        font: inherit;
        font-weight: 700;
        cursor: pointer;
        transition: color .18s, background-color .18s;
    }

    .section-toggle:hover {
        color: #0052cc;
        background-color: rgba(0, 82, 204, .07);
    }

    .section-toggle:focus-visible {
        outline: 2px solid rgba(0, 82, 204, .45);
        outline-offset: 3px;
    }

    .section-chevron {
        display: inline-block;
        color: #7a869a;
        font-size: 14px;
        transition: transform .18s;
    }

    .section-toggle[aria-expanded="false"] .section-chevron {
        transform: rotate(90deg);
    }

    .stat-title-row {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 8px;
    }

    .stat-card .title {
        font-size: 12px;
        font-weight: 700;
        color: #5e6c84;
    }

    .stat-card .value {
        display: block;
        margin-top: 7px;
        font-size: 25px;
        font-weight: 800;
        line-height: 1.3;
        direction: ltr;
        text-align: right;
    }

    .stat-card.total .value {
        color: #0052cc;
    }

    .stat-card.active .value {
        color: #00875a;
    }

    .overdue-kpi { border-color: #ffbdad; background: #fff1f0; cursor: pointer; transition: border-color .15s ease, box-shadow .15s ease, background .15s ease; }
    .overdue-kpi .value { color: #bf2600; }
    .overdue-kpi:hover, .overdue-kpi:focus-visible { border-color: #de350b; box-shadow: 0 0 0 3px rgba(222, 53, 11, .14); outline: none; }
    .overdue-kpi.is-active { border: 2px solid #bf2600; background: #ffe5e0; box-shadow: 0 0 0 3px rgba(191, 38, 0, .16); }
    .overdue-count { display:inline-block; margin:4px; color:#bf2600; font-size:11px; font-weight:700; }
    .epics-modal { width:min(900px,96vw); }
    .epic-detail { padding:12px 18px; border-top:1px solid #dfe1e6; }
    .epic-detail h4,.epic-detail h5 { margin:6px 0; }
    .epic-detail p { margin:4px 0 10px; }
    .epics-table-wrap { overflow:auto; padding:12px 18px 18px; }
    .epics-table { width:100%; border-collapse:collapse; text-align:right; }
    .epics-table th,.epics-table td { padding:9px; border-bottom:1px solid #ebecf0; }
    .epic-state { display:inline-block; padding:2px 8px; border-radius:12px; background:#deebff; color:#0747a6; }
    .epic-state.done { background:#e3fcef; color:#006644; }
    .epic-state.late { background:#ffebe6; color:#bf2600; }
    .epic-state.complete { background:#f4f5f7; color:#6b778c; }

    .stat-card.archived .value {
        color: #de350b;
    }

    .stat-card.rate .value {
        color: #6554c0;
    }

    .card-chevron {
        color: #7a869a;
        font-size: 15px;
        transition: transform .18s;
    }

    .is-collapsed .card-chevron {
        transform: rotate(90deg);
    }

    .card-hint {
        display: block;
        margin-top: 3px;
        font-size: 10px;
        color: #7a869a;
    }

    .progress-bar-bg {
        display: block;
        width: 100%;
        height: 7px;
        margin-top: 6px;
        overflow: hidden;
        background: #ebecf0;
        border-radius: 5px;
    }

    .progress-bar-fill {
        display: block;
        height: 100%;
        background: #6554c0;
        transition: width .2s ease;
    }

    /* عنوان‌ها و جدول‌ها */
    .section-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 12px;
        margin: 26px 4px 11px;
    }

    .section-header h2 {
        margin: 0;
        font-size: 16px;
        color: #172b4d;
    }

    .header-action-btn {
        padding: 7px 12px;
        border-radius: 6px;
        background: #505f79;
        color: #fff;
        text-decoration: none;
        font-size: 12px;
        white-space: nowrap;
    }

    .header-action-btn:hover {
        background: #42526e;
    }

    .count-badge {
        padding: 2px 8px;
        border-radius: 12px;
        background: #ebecf0;
        color: #344563;
        font-size: 12px;
    }

    .section-collapsed {
        display: none;
    }

    .table-container {
        width: 100%;
        max-width: 100%;
        margin-bottom: 24px;
        overflow-x: auto;
        overflow-y: hidden;
        direction: rtl;
        background: #fff;
        border: 1px solid #dfe1e6;
        border-radius: 8px;
        box-shadow: 0 4px 12px rgba(9, 30, 66, .08);
        -webkit-overflow-scrolling: touch;
    }

    table {
        width: 100%;
        border-collapse: collapse;
        table-layout: fixed;
        direction: rtl;
        font-size: 13px;
        line-height: 1.5;
    }

    /*
     * width: 100% فضای خالی مانیتور بزرگ را پر می‌کند.
     * min-width ستون‌های جدول را در مانیتور کوچک له نمی‌کند.
     */
    #activeProjectsTable {
        min-width: 1955px;
    }

    #archivedProjectsTable {
        min-width: 1560px;
    }

    thead {
        background: linear-gradient(180deg, #0747a6, #0052cc);
        color: #fff;
    }

    thead.archived-head {
        background: linear-gradient(180deg, #505f79, #344563);
    }

    th,
    td {
        padding: 11px 12px;
        border-bottom: 1px solid #dfe1e6;
        text-align: right;
        vertical-align: middle;
    }

    th.sortable {
        cursor: pointer;
        user-select: none;
        white-space: normal;
        overflow-wrap: anywhere;
        line-height: 1.45;
    }

    th.sortable:hover {
        background: rgba(255, 255, 255, .15);
    }

    .sort-icon {
        font-size: 11px;
        opacity: .8;
    }

    /* عرض ستون‌های جدول فعال */
    #activeProjectsTable th:nth-child(1),
    #activeProjectsTable td:nth-child(1) {
        width: 45px;
        text-align: center;
    }

    #activeProjectsTable th:nth-child(2),
    #activeProjectsTable td:nth-child(2) {
        width: 130px;
    }

    #activeProjectsTable th:nth-child(3),
    #activeProjectsTable td:nth-child(3) {
        width: 75px;
        text-align: center;
    }

    #activeProjectsTable th:nth-child(4),
    #activeProjectsTable td:nth-child(4) {
        width: 200px;
    }

    #activeProjectsTable th:nth-child(5),
    #activeProjectsTable td:nth-child(5) {
        width: 130px;
    }

    #activeProjectsTable th:nth-child(6),
    #activeProjectsTable td:nth-child(6) {
        width: 180px;
    }

    #activeProjectsTable th:nth-child(7),
    #activeProjectsTable td:nth-child(7) {
        width: 210px;
    }

    #activeProjectsTable th:nth-child(8),
    #activeProjectsTable td:nth-child(8) {
        width: 155px;
        text-align: center;
    }

    #activeProjectsTable th:nth-child(9),
    #activeProjectsTable td:nth-child(9) {
        width: 110px;
        text-align: center;
    }

    #activeProjectsTable th:nth-child(10),
    #activeProjectsTable td:nth-child(10) {
        width: 190px;
        text-align: center;
        white-space: normal;
        overflow-wrap: anywhere;
    }

    #activeProjectsTable th:nth-child(11),
    #activeProjectsTable td:nth-child(11) {
        width: 380px;
        white-space: normal;
        overflow-wrap: anywhere;
    }

    #activeProjectsTable th:nth-child(12),
    #activeProjectsTable td:nth-child(12) {
        width: 150px;
        text-align: center;
    }

    /* عرض ستون‌های جدول آرشیوی */
    #archivedProjectsTable th:nth-child(1),
    #archivedProjectsTable td:nth-child(1) {
        width: 45px;
        text-align: center;
    }

    #archivedProjectsTable th:nth-child(2),
    #archivedProjectsTable td:nth-child(2) {
        width: 130px;
    }

    #archivedProjectsTable th:nth-child(3),
    #archivedProjectsTable td:nth-child(3) {
        width: 75px;
        text-align: center;
    }

    #archivedProjectsTable th:nth-child(4),
    #archivedProjectsTable td:nth-child(4) {
        width: 200px;
    }

    #archivedProjectsTable th:nth-child(5),
    #archivedProjectsTable td:nth-child(5) {
        width: 130px;
    }

    #archivedProjectsTable th:nth-child(6),
    #archivedProjectsTable td:nth-child(6) {
        width: 210px;
    }

    #archivedProjectsTable th:nth-child(7),
    #archivedProjectsTable td:nth-child(7) {
        width: 110px;
        text-align: center;
    }

    #archivedProjectsTable th:nth-child(8),
    #archivedProjectsTable td:nth-child(8) {
        width: 130px;
        text-align: center;
    }

    #archivedProjectsTable th:nth-child(9),
    #archivedProjectsTable td:nth-child(9) {
        width: 380px;
        overflow-wrap: anywhere;
    }

    #archivedProjectsTable th:nth-child(10),
    #archivedProjectsTable td:nth-child(10) {
        width: 150px;
        text-align: center;
    }

    .category-badge {
        display: inline-block;
        padding: 3px 8px;
        background: #ebecf0;
        border-radius: 4px;
        color: #344563;
        font-size: 11.5px;
    }

    .project-key-badge {
        display: inline-block;
        padding: 3px 8px;
        background: #fff;
        border: 1px solid #b3d4ff;
        border-radius: 4px;
        color: #0052cc;
        font-family: monospace;
        font-weight: bold;
        text-align: center;
        text-decoration: none;
        white-space: nowrap;
    }

    .project-key-badge.archived {
        color: #505f79;
        border-color: #c1c7d0;
    }

    .project-title-link {
        color: #0052cc;
        font-weight: 600;
        line-height: 1.5;
        text-decoration: none;
        overflow-wrap: anywhere;
    }

    .project-title-link.archived {
        color: #42526e;
    }

    .sprint-pill,
    .epic-pill {
        display: inline-block;
        margin: 2px;
        padding: 2px 7px;
        border-radius: 4px;
        font-size: 11px;
        text-decoration: none;
        white-space: nowrap;
    }

    .sprint-pill,
    .epic-closed {
        background: #e3fcef;
        color: #006644;
        border: 1px solid #abf5d1;
    }

    .epic-inprog {
        background: #deebff;
        color: #0747a6;
        border: 1px solid #b3d4ff;
    }

    .epics-cell {
        overflow-wrap: anywhere;
    }

    .progress-wrap {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        white-space: nowrap;
    }

    .progress-wrap .progress-bar-bg {
        width: 65px;
        margin-top: 0;
    }

    .progress-bar-fill-epic {
        display: block;
        height: 100%;
        background: #36b37e;
    }

    .progress-wrap small {
        color: #6b778c;
        font-size: 11px;
    }

    .progress-error {
        color: #bf2600;
        font-weight: bold;
        font-size: 11px;
    }

    .no-sprint,
    .no-desc,
    .no-doc {
        color: #7a869a;
        font-size: 11.5px;
        font-style: italic;
    }

    .date-badge {
        display: inline-block;
        padding: 3px 6px;
        background: #ebecf0;
        border-radius: 4px;
        color: #42526e;
        direction: ltr;
        font-size: 11.5px;
        white-space: nowrap;
    }

    .date-badge.no-issue {
        background: #fff0b3;
        color: #172b4d;
    }

    .date-badge.active-running {
        background: #e3fcef;
        color: #006644;
    }

    .date-badge.archived-closed {
        background: #ffebe6;
        color: #bf2600;
    }

    .desc-cell {
        color: #253858;
        font-size: 11.5px;
        line-height: 1.7;
        overflow-wrap: anywhere;
    }

    .docs-cell {
        text-align: center;
    }

    .docs-open-btn {
        display: inline-block;
        padding: 5px 10px;
        border: 1px solid #b3d4ff;
        border-radius: 4px;
        background: #deebff;
        color: #0747a6;
        cursor: pointer;
        font-size: 11px;
        font-weight: 500;
        white-space: nowrap;
    }

    .docs-open-btn:hover {
        background: #cce0ff;
        border-color: #4c9aff;
    }

    .empty-row td,
    .filtered-empty-row td {
        padding: 24px;
        color: #6b778c;
        text-align: center;
    }

    .footer-bar {
        margin-top: 40px;
        padding-top: 16px;
        border-top: 1px solid #dfe1e6;
        color: #6b778c;
        font-size: 12px;
        text-align: center;
    }

    /* پنجرهٔ مستندات */
    .modal-backdrop {
        position: fixed;
        inset: 0;
        z-index: 10000;
        display: none;
        align-items: center;
        justify-content: center;
        padding: 20px;
        background: rgba(9, 30, 66, .55);
    }

    .modal-backdrop.open {
        display: flex;
    }

    .docs-modal {
        display: flex;
        flex-direction: column;
        width: min(520px, 96vw);
        max-height: 82vh;
        overflow: hidden;
        background: #fff;
        border-radius: 8px;
        box-shadow: 0 12px 40px rgba(9, 30, 66, .28);
    }

    .modal-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        padding: 14px 18px;
        border-bottom: 1px solid #dfe1e6;
        background: #f4f5f7;
    }

    .modal-header h3 {
        margin: 0;
        color: #172b4d;
        font-size: 14px;
    }

    .modal-close {
        border: 0;
        background: transparent;
        color: #505f79;
        cursor: pointer;
        font-size: 20px;
        line-height: 1;
    }

    .modal-close:hover {
        color: #172b4d;
    }

    .docs-list {
        padding: 12px 18px 18px;
        overflow-y: auto;
    }

    .doc-row {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 14px;
        padding: 10px 0;
        border-bottom: 1px solid #ebecf0;
    }

    .doc-row:last-child {
        border-bottom: none;
    }

    .doc-info {
        min-width: 0;
        overflow-wrap: anywhere;
    }

    .doc-name {
        color: #172b4d;
        font-size: 12px;
        font-weight: 600;
    }

    .doc-issue {
        display: block;
        margin-top: 3px;
        color: #6b778c;
        font-size: 11px;
    }

    .doc-link {
        flex: 0 0 auto;
        padding: 5px 10px;
        border-radius: 4px;
        background: #0052cc;
        color: #fff;
        font-size: 11px;
        text-decoration: none;
        white-space: nowrap;
    }

    .doc-link:hover {
        background: #0065ff;
    }

    @media (max-width: 900px) {
        .stats-container {
            grid-template-columns: repeat(2, minmax(0, 1fr));
        }

        body {
            margin: 14px;
        }
    }

    @media (max-width: 520px) {
        .stats-container {
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 9px;
        }

        .stat-card {
            padding: 12px;
        }

        .filter-group {
            flex-basis: calc(50% - 6px);
            min-width: 0;
        }

        .filter-group label {
            white-space: normal;
        }
    }
</style>
</head>

<body>

<!-- فیلترها در بالای کارت‌ها -->
<div class="filter-bar" role="group" aria-label="فیلتر پروژه‌ها">

    <div class="filter-group">
        <label for="catFilter">دسته</label>
        <select id="catFilter"
                class="filter-select"
                onchange="filterTables()">
            <option value="ALL">همه دسته‌ها</option>
            ${catOptions}
        </select>
    </div>

    <div class="filter-group">
        <label for="leadFilter">مدیر</label>
        <select id="leadFilter"
                class="filter-select"
                onchange="filterTables()">
            <option value="ALL">همه مدیران</option>
            ${leadOptions}
        </select>
    </div>

    <div class="filter-group">
        <label for="sprintFilter">اسپرینت</label>
        <select id="sprintFilter"
                class="filter-select"
                onchange="filterTables()">
            <option value="ALL">همه</option>
            <option value="WITH">دارای اسپرینت</option>
            <option value="WITHOUT">بدون اسپرینت</option>
        </select>
    </div>

    <div class="filter-group">
        <label for="createdFilter">ایجادشده</label>
        <select id="createdFilter"
                class="filter-select"
                onchange="filterTables()">
            <option value="ALL">همه زمان‌ها</option>
            <option value="RECENT">۳۰ روز اخیر</option>
        </select>
    </div>

    <div class="filter-group">
        <label for="archiveFilter">آرشیو</label>
        <select id="archiveFilter"
                class="filter-select"
                onchange="filterTables()">
            <option value="ALL">همه زمان‌ها</option>
            <option value="LAST7">
                به‌روزرسانی در ۷ روز اخیر
            </option>
        </select>
    </div>

    <p class="filter-help">
        فیلتر اسپرینت فقط روی پروژه‌های فعال و فیلتر آرشیو فقط
        روی پروژه‌های آرشیوشده اعمال می‌شود.
    </p>
</div>

<!-- اعداد این کارت‌ها از ردیف‌های منطبق با فیلتر محاسبه می‌شوند -->
<div class="stats-container" aria-label="خلاصه نتایج فیلترشده">

    <div id="overdueKpi" class="stat-card overdue-kpi" role="button" tabindex="0" aria-pressed="false" aria-label="فیلتر پروژه‌های دارای اپیک با تأخیر" onclick="toggleOverdueFilter()" onkeydown="if (event.key === 'Enter' || event.key === ' ') { event.preventDefault(); toggleOverdueFilter(); }">
        <div class="title">اپیک‌های دارای تأخیر</div>
        <span class="value">${overdueEpicsTotal}</span>
    </div>

    <div class="stat-card total">
        <div class="title">کل پروژه‌های هدف‌دار</div>
        <span class="value" id="totalStat">${totalCount}</span>
    </div>

    <div class="stat-card active">
        <div class="title">پروژه‌های فعال</div>
        <span class="value" id="activeStat">${activeCount}</span>
    </div>

    <div class="stat-card archived">
        <div class="title">پروژه‌های آرشیوشده</div>
        <span class="value" id="archivedStat">${archivedCount}</span>
    </div>

    <div class="stat-card rate">
        <div class="title">نرخ آرشیو پروژه‌ها</div>
        <span class="value" id="archiveRateStat">${archiveRate}٪</span>

        <span class="progress-bar-bg">
            <span id="archiveRateBar"
                  class="progress-bar-fill"
                  style="width:${archiveRate}%;"></span>
        </span>
    </div>
</div>

<div class="section-header">
    <h2 class="section-toggle" role="button" tabindex="0"
        aria-controls="activeTableContainer" aria-expanded="true"
        onclick="toggleProjectSection('active', this)"
        onkeydown="if (event.key === 'Enter' || event.key === ' ') { event.preventDefault(); toggleProjectSection('active', this); }">
        پروژه‌های فعال
        <span id="activeCountBadge" class="count-badge">${activeCount}</span>
        <span class="section-chevron" aria-hidden="true">▾</span>
    </h2>
</div>
<div id="activeTableContainer" class="table-container">
    <table id="activeProjectsTable">
        <thead>
            <tr>
                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','index','number',this)">
                    # <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','cat','string',this)">
                    دسته‌بندی <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','key','string',this)">
                    کلید <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','name','string',this)">
                    نام پروژه <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','lead','string',this)">
                    مدیر پروژه <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','sprint','string',this)">
                    اسپرینت فعال <span class="sort-icon">⇅</span>
                </th>

                <th>اپیک‌ها</th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','progress','number',this)">
                    پیشرفت اپیک‌ها <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','created','date',this)">
                    تاریخ ساخت <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','updated','date',this)">
                    وضعیت / آخرین به‌روزرسانی
                    <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','desc','string',this)">
                    توضیحات <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('activeProjectsTable','doc-count','number',this)">
                    مستندات و فایل‌ها
                    <span class="sort-icon">⇅</span>
                </th>
            </tr>
        </thead>

        <tbody>${activeRowsHtml}</tbody>
    </table>
</div>

<div class="section-header">
    <h2 class="section-toggle" role="button" tabindex="0"
        aria-controls="archivedTableContainer" aria-expanded="true"
        onclick="toggleProjectSection('archived', this)"
        onkeydown="if (event.key === 'Enter' || event.key === ' ') { event.preventDefault(); toggleProjectSection('archived', this); }">
        پروژه‌های آرشیوشده
        <span id="archivedCountBadge" class="count-badge">${archivedCount}</span>
        <span class="section-chevron" aria-hidden="true">▾</span>
    </h2>

    <a href="${esc(archivedDashboardUrl)}"
       class="header-action-btn">
        🗄️ مشاهده داشبورد آرشیو ←
    </a>
</div>
<div id="archivedTableContainer" class="table-container">
    <table id="archivedProjectsTable">
        <thead class="archived-head">
            <tr>
                <th class="sortable"
                    onclick="universalSort('archivedProjectsTable','index','number',this)">
                    # <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('archivedProjectsTable','cat','string',this)">
                    دسته‌بندی <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('archivedProjectsTable','key','string',this)">
                    کلید <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('archivedProjectsTable','name','string',this)">
                    نام پروژه <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('archivedProjectsTable','lead','string',this)">
                    مدیر پروژه <span class="sort-icon">⇅</span>
                </th>

                <th>اپیک‌ها</th>

                <th class="sortable"
                    onclick="universalSort('archivedProjectsTable','created','date',this)">
                    تاریخ ساخت <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('archivedProjectsTable','updated','date',this)">
                    آخرین به‌روزرسانی
                    <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('archivedProjectsTable','desc','string',this)">
                    توضیحات <span class="sort-icon">⇅</span>
                </th>

                <th class="sortable"
                    onclick="universalSort('archivedProjectsTable','doc-count','number',this)">
                    مستندات و فایل‌ها
                    <span class="sort-icon">⇅</span>
                </th>
            </tr>
        </thead>

        <tbody>${archivedRowsHtml}</tbody>
    </table>
</div>

<div class="footer-bar">
    Developed by <strong>Nasim Navaei</strong>
    | <span>v4.5</span>
</div>

<div id="docsModalBackdrop"
     class="modal-backdrop"
     onclick="closeDocuments(event)">

    <section class="docs-modal"
             role="dialog"
             aria-modal="true"
             aria-labelledby="docsModalTitle">

        <div class="modal-header">
            <h3 id="docsModalTitle">
                مستندات پروژه
            </h3>

            <button type="button"
                    class="modal-close"
                    aria-label="بستن"
                    onclick="closeDocuments()">
                ×
            </button>
        </div>

        <div id="docsList" class="docs-list"></div>
    </section>
</div>

<div id="epicsModalBackdrop" class="modal-backdrop" onclick="closeEpics(event)">
  <section id="epicsModal" class="docs-modal epics-modal" role="dialog" aria-modal="true" aria-labelledby="epicsModalTitle">
    <div class="modal-header"><h3 id="epicsModalTitle">ددلاین اپیک‌ها</h3><button type="button" class="modal-close" aria-label="بستن" onclick="closeEpics()">×</button></div>
    <div id="epicsList" class="epics-table-wrap"></div>
  </section>
</div>

<script>
var sortStates = {};
var activeOverdueFilter = false;

function toggleOverdueFilter() {
    activeOverdueFilter = !activeOverdueFilter;
    document.body.classList.toggle("overdue-filter-on", activeOverdueFilter);

    var card = document.getElementById("overdueKpi");
    if (card) {
        card.classList.toggle("is-active", activeOverdueFilter);
        card.setAttribute("aria-pressed", String(activeOverdueFilter));
    }

    filterTables();
}

function openEpics(button) {
    var row = button.closest(".project-row"), epics = [];
    try { epics = JSON.parse(row.getAttribute("data-epics") || "[]"); } catch (e) {}
    document.getElementById("epicsModalTitle").textContent = "اپیک‌ها و ددلاین‌های پروژه " + (row.getAttribute("data-key") || "");
    var host = document.getElementById("epicsList"); host.textContent = "";
    var table = document.createElement("table"); table.className = "epics-table";
    var head = document.createElement("thead"), hr = document.createElement("tr");
    ["کلید اپیک", "خلاصه", "وضعیت", "ددلاین", "موعد"].forEach(function(t) { var th=document.createElement("th"); th.textContent=t; hr.appendChild(th); });
    head.appendChild(hr); table.appendChild(head);
    var body = document.createElement("tbody");
    epics.forEach(function(epic) {
        var tr=document.createElement("tr"), keyCell=document.createElement("td"), link=document.createElement("a");
        link.href="${baseUrl}/browse/" + encodeURIComponent(epic.key || ""); link.target="_blank"; link.rel="noopener noreferrer"; link.textContent=epic.key || "-"; keyCell.appendChild(link); tr.appendChild(keyCell);
        [epic.summary || "-"].forEach(function(v){var td=document.createElement("td");td.textContent=v;tr.appendChild(td);});
        var st=document.createElement("td"), badge=document.createElement("span"); badge.className="epic-state" + (epic.completed ? " complete" : (epic.isOverdue ? " late" : " done")); badge.textContent=epic.status || "نامشخص"; st.appendChild(badge); tr.appendChild(st);
        var due=document.createElement("td"); due.textContent=epic.jalaliDueDate || "بدون تاریخ"; tr.appendChild(due);
        var state=document.createElement("td"), flag=document.createElement("span"); flag.className="epic-state" + (epic.completed ? " complete" : (epic.isOverdue ? " late" : " done")); flag.textContent=epic.completed ? "تکمیل‌شده" : (epic.isOverdue ? "گذشته از موعد" : "در موعد"); state.appendChild(flag); tr.appendChild(state); body.appendChild(tr);
    });
    if (!epics.length) { var tr=document.createElement("tr"), td=document.createElement("td"); td.colSpan=5; td.textContent="برای این پروژه اپیکی ثبت نشده است."; tr.appendChild(td); body.appendChild(tr); }
    table.appendChild(body); host.appendChild(table);
    epics.forEach(function(epic) {
        var detail=document.createElement("section"); detail.className="epic-detail";
        var title=document.createElement("h4"); title.textContent=(epic.key || "") + " - " + (epic.summary || "-"); detail.appendChild(title);
        var info=document.createElement("p"); info.textContent="وضعیت: " + (epic.status || "نامشخص") + " | موعد فعلی: " + (epic.jalaliDueDate || "بدون تاریخ"); detail.appendChild(info);
        var changes=(epic.dueDateHistory || []).filter(function(change){return change.oldString !== change.newString;});
        if(changes.length){
            var historyTitle=document.createElement("h5"); historyTitle.textContent="تغییرات موعد"; detail.appendChild(historyTitle);
            var hist=document.createElement("div"); hist.className="epic-due-history";
            changes.forEach(function(change){
                var line=document.createElement("p"); line.className="epic-due-change";
                line.textContent=(change.oldString || "بدون تاریخ") + " → " + (change.newString || "بدون تاریخ") + " | " + (change.author || "نامشخص") + " | " + (change.changedDate || "-");
                hist.appendChild(line);
            });
            detail.appendChild(hist);
        }
        host.appendChild(detail);
    });
    document.getElementById("epicsModalBackdrop").classList.add("open");
}
function closeEpics(event) { if(event && event.target !== event.currentTarget) return; document.getElementById("epicsModalBackdrop").classList.remove("open"); }

/* The section heading itself is the toggle trigger. */
function toggleProjectSection(kind, trigger) {
    var container = document.getElementById(
        kind === "active" ? "activeTableContainer" : "archivedTableContainer"
    );
    var willCollapse = !container.classList.contains("section-collapsed");
    container.classList.toggle("section-collapsed", willCollapse);
    trigger.setAttribute("aria-expanded", String(!willCollapse));
}

function universalSort(tableId, field, type, headerElement) {
    var tbody = document.querySelector(
        "#" + tableId + " tbody"
    );

    var rows = Array.from(
        tbody.querySelectorAll(".project-row")
    );

    if (!rows.length) return;

    var stateKey = tableId + "_" + field;

    var direction =
        sortStates[stateKey] === "asc" ?
            "desc" :
            "asc";

    sortStates[stateKey] = direction;

    headerElement
        .closest("tr")
        .querySelectorAll(".sort-icon")
        .forEach(function(icon) {
            icon.innerText = "⇅";
        });

    headerElement.querySelector(".sort-icon").innerText =
        direction === "asc" ? "▲" : "▼";

    rows.sort(function(a, b) {
        var valueA =
            a.getAttribute("data-" + field) || "";

        var valueB =
            b.getAttribute("data-" + field) || "";

        if (type === "number" || type === "date") {
            var numberA = Number(valueA) || 0;
            var numberB = Number(valueB) || 0;

            if (type === "date") {
                if (!numberA && numberB) return 1;
                if (!numberB && numberA) return -1;
            }

            return direction === "asc" ?
                numberA - numberB :
                numberB - numberA;
        }

        if (field === "cat") {
            if (
                valueA === "بدون دسته‌بندی" &&
                valueB !== "بدون دسته‌بندی"
            ) return 1;

            if (
                valueA !== "بدون دسته‌بندی" &&
                valueB === "بدون دسته‌بندی"
            ) return -1;
        }

        var comparison = valueA.localeCompare(
            valueB,
            "fa",
            {
                numeric: true,
                sensitivity: "base"
            }
        );

        return direction === "asc" ?
            comparison :
            -comparison;
    });

    rows.forEach(function(row) {
        tbody.appendChild(row);
    });

    filterTables();
}

function updateEmptyMessage(tableId, visibleCount) {
    var table = document.getElementById(tableId);
    var tbody = table.querySelector("tbody");

    var oldMessage =
        tbody.querySelector(".filtered-empty-row");

    if (oldMessage) {
        oldMessage.remove();
    }

    var hasProjects =
        tbody.querySelector(".project-row") !== null;

    if (hasProjects && visibleCount === 0) {
        var row = document.createElement("tr");
        row.className = "filtered-empty-row";

        var cell = document.createElement("td");
        cell.colSpan =
            tableId === "activeProjectsTable" ?
                12 :
                10;

        cell.textContent =
            "پروژه‌ای مطابق فیلترهای انتخاب‌شده یافت نشد.";

        row.appendChild(cell);
        tbody.appendChild(row);
    }
}

function filterTables() {
    var category =
        document.getElementById("catFilter").value;

    var lead =
        document.getElementById("leadFilter").value;

    var sprintFilter =
        document.getElementById("sprintFilter").value;

    var createdFilter =
        document.getElementById("createdFilter").value;

    var archiveFilter =
        document.getElementById("archiveFilter").value;

    var activeVisible = 0;
    var archivedVisible = 0;

    document
        .querySelectorAll(".project-row")
        .forEach(function(row) {

            var archived =
                row.classList.contains("archived-row");

            var hasSprint =
                row.getAttribute("data-has-sprint") === "1";

            var isRecent30 =
                row.getAttribute("data-recent30") === "1";

            var isArchive7 =
                row.getAttribute("data-archive7") === "1";

            var matchCategory =
                category === "ALL" ||
                row.getAttribute("data-cat") === category;

            var matchLead =
                lead === "ALL" ||
                row.getAttribute("data-lead") === lead;

            /*
             * اسپرینت صرفاً برای پروژه‌های فعال معنا دارد؛
             * انتخابش پروژه‌های آرشیوشده را حذف نمی‌کند.
             */
            var matchSprint =
                archived ||
                sprintFilter === "ALL" ||
                (sprintFilter === "WITH" && hasSprint) ||
                (sprintFilter === "WITHOUT" && !hasSprint);

            /*
             * بازه ایجاد روی هر دو جدول اعمال می‌شود.
             */
            var matchCreated =
                createdFilter === "ALL" ||
                (createdFilter === "RECENT" && isRecent30);

            /*
             * فیلتر آرشیو فقط روی جدول آرشیوی اعمال می‌شود؛
             * انتخاب آن پروژه‌های فعال را حذف نمی‌کند.
             */
            var overdueOnly = activeOverdueFilter;
            var matchOverdue = !overdueOnly || Number(row.getAttribute("data-overdue") || 0) > 0;

            var matchArchive =
                !archived ||
                archiveFilter === "ALL" ||
                (archiveFilter === "LAST7" && isArchive7);

            var visible =
                matchCategory &&
                matchLead &&
                matchSprint &&
                matchCreated &&
                matchArchive &&
                matchOverdue;

            row.style.display =
                visible ? "" : "none";

            if (visible) {
                if (archived) {
                    archivedVisible++;
                } else {
                    activeVisible++;
                }
            }
        });

    /*
     * شماره ردیف‌ها با ترتیب فعلی جدول و نتایج
     * قابل‌مشاهده از نو تنظیم می‌شوند.
     */
    [
        [
            "#activeProjectsTable .active-row",
            ".row-num"
        ],
        [
            "#archivedProjectsTable .archived-row",
            ".row-num-archived"
        ]
    ].forEach(function(config) {

        var number = 0;

        document
            .querySelectorAll(config[0])
            .forEach(function(row) {

                if (row.style.display !== "none") {
                    var cell =
                        row.querySelector(config[1]);

                    if (cell) {
                        cell.textContent =
                            String(++number);
                    }
                }
            });
    });

    updateEmptyMessage(
        "activeProjectsTable",
        activeVisible
    );

    updateEmptyMessage(
        "archivedProjectsTable",
        archivedVisible
    );

    /* فیلتر overdue با dropdownها ترکیب می‌شود و شمارنده‌های جدول به‌روز می‌شوند. */
    document.getElementById("activeCountBadge").textContent = String(activeVisible);
    document.getElementById("archivedCountBadge").textContent = String(archivedVisible);
}

function openDocuments(button) {
    var documents = [];

    try {
        documents = JSON.parse(
            button.getAttribute("data-documents") || "[]"
        );
    } catch (error) {
        documents = [];
    }

    var row =
        button.closest(".project-row");

    var projectKey =
        row ? row.getAttribute("data-key") : "";

    var list =
        document.getElementById("docsList");

    var title =
        document.getElementById("docsModalTitle");

    title.textContent =
        "مستندات پروژه " + projectKey;

    list.textContent = "";

    documents.forEach(function(doc) {
        var item =
            document.createElement("div");

        item.className =
            "doc-row";

        var info =
            document.createElement("div");

        info.className =
            "doc-info";

        var name =
            document.createElement("div");

        name.className =
            "doc-name";

        name.textContent =
            doc.filename || "فایل بدون نام";

        var issue =
            document.createElement("span");

        issue.className =
            "doc-issue";

        issue.textContent =
            "Issue: " + (doc.issueKey || "-");

        var link =
            document.createElement("a");

        link.className =
            "doc-link";

        link.href =
            doc.url || "#";

        link.target =
            "_blank";

        link.rel =
            "noopener noreferrer";

        link.textContent =
            "باز کردن فایل";

        info.appendChild(name);
        info.appendChild(issue);

        item.appendChild(info);
        item.appendChild(link);

        list.appendChild(item);
    });

    document
        .getElementById("docsModalBackdrop")
        .classList.add("open");
}

function closeDocuments(event) {
    if (
        event &&
        event.target !== event.currentTarget
    ) return;

    document
        .getElementById("docsModalBackdrop")
        .classList.remove("open");
}

document.addEventListener(
    "keydown",
    function(event) {
        if (event.key === "Escape") {
            document.getElementById("docsModalBackdrop").classList.remove("open");
            document.getElementById("epicsModalBackdrop").classList.remove("open");
        }
    }
);

window.addEventListener("load", filterTables);
</script>

</body>
</html>
"""

    return Response.ok(fullHtml)
        .type(MediaType.TEXT_HTML_TYPE)
        .build()
}
