<template>
    <h2>Summary</h2>

    <div id="summary">
        <p>
            <a href="https://en.wikipedia.org/wiki/ISO_8601">ISO string</a> as
            <a href="https://anders.nemonisimors.com/currentTime.php">Zulu (UTC)</a>:
            <time id="isoString" :class="{ 'in-the-past': inThePast }">{{
                actualDateTimeZulu
            }}</time>
        </p>

        <div id="summary-table">
            <table>
                <tbody>
                    <tr
                        v-for="timeZone in timeZones"
                        :key="timeZone.id"
                        :class="{
                            'utc-time-zone': timeZone.id === 'UTC',
                            'current-local-time-zone':
                                timeZone.id === currentLocalTimeZoneIdentifier,
                        }"
                    >
                        <td
                            :class="
                                getConvenienceIndicator(
                                    startTime
                                        .plus({ hours: displayedColumnIndex })
                                        .setZone(timeZone.id),
                                )
                            "
                        >
                            &nbsp;
                        </td>

                        <th>
                            {{ timeZone.prettyId }}
                        </th>

                        <td>
                            {{
                                startTime
                                    .plus({ hours: displayedColumnIndex })
                                    .setZone(timeZone.id)
                                    .toFormat("ccc dd MMM HH:mm [ZZ]")
                            }}
                        </td>

                        <td
                            :class="
                                getConvenienceIndicator(
                                    startTime
                                        .plus({ hours: displayedColumnIndex })
                                        .setZone(timeZone.id),
                                )
                            "
                        >
                            &nbsp;
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="copy-controls">
            <button
                type="button"
                :disabled="lockedColumnIndex === null"
                :class="{ copied: copiedControl === 'utc' }"
                :aria-label="copiedControl === 'utc' ? 'UTC time copied' : 'Copy UTC time'"
                @click="copyUtcTime"
            >
                <span :class="{ 'visually-hidden': copiedControl === 'utc' }">Copy UTC time</span>
                <span
                    v-if="copiedControl === 'utc'"
                    class="copy-checkmark"
                    aria-hidden="true"
                ></span>
            </button>

            <button
                type="button"
                :disabled="lockedColumnIndex === null"
                :class="{ copied: copiedControl === 'markdown' }"
                :aria-label="copiedControl === 'markdown' ? 'Markdown copied' : 'Copy Markdown'"
                @click="copyMarkdown"
            >
                <span :class="{ 'visually-hidden': copiedControl === 'markdown' }">
                    Copy Markdown
                </span>
                <span
                    v-if="copiedControl === 'markdown'"
                    class="copy-checkmark"
                    aria-hidden="true"
                ></span>
            </button>
        </div>

        <p v-if="copyError" class="copy-error" role="alert">
            {{ copyError }}
        </p>
    </div>
</template>

<script setup>
import { DateTime } from "luxon";
import { computed, ref } from "vue";
import { getConvenienceIndicator } from "../util";

const props = defineProps({
    timeZones: Array,
    currentLocalTimeZoneIdentifier: String,
    startTime: DateTime,
    columnIndex: Number,
    lockedColumnIndex: {
        type: Number,
        default: null,
    },
});

const copiedControl = ref(null);
const copyError = ref("");

const displayedColumnIndex = computed(() =>
    props.lockedColumnIndex !== null ? props.lockedColumnIndex : props.columnIndex,
);

const displayedDateTime = computed(() =>
    props.startTime.plus({ hours: displayedColumnIndex.value }),
);

const actualDateTimeZulu = computed(() =>
    displayedDateTime.value.setZone("UTC").toISO({ suppressSeconds: true }),
);

const inThePast = computed(() => displayedDateTime.value.diff(DateTime.now()) < 0);

const markdownText = computed(() => {
    if (props.lockedColumnIndex === null) {
        return "";
    }

    const utcTime = actualDateTimeZulu.value;
    const lines = [
        "## Meeting time",
        "",
        `**UTC:** \`${utcTime}\``,
        "",
        "| Time zone | Local time | UTC offset |",
        "| --- | --- | --- |",
    ];

    props.timeZones.forEach((timeZone) => {
        const dateTime = props.startTime
            .plus({ hours: props.lockedColumnIndex })
            .setZone(timeZone.id);

        lines.push(
            `| ${timeZone.prettyId} | ${dateTime.toFormat("ccc dd MMM HH:mm")} | ${dateTime.toFormat("ZZ")} |`,
        );
    });

    return lines.join("\n");
});

async function copyText(text, controlName) {
    copyError.value = "";

    try {
        await navigator.clipboard.writeText(text);
        copiedControl.value = controlName;

        setTimeout(() => {
            copiedControl.value = null;
        }, 1500);
    } catch (error) {
        copiedControl.value = null;
        copyError.value = "Could not copy to clipboard.";

        setTimeout(() => {
            copyError.value = "";
        }, 2500);
    }
}

async function copyUtcTime() {
    if (actualDateTimeZulu.value) {
        await copyText(actualDateTimeZulu.value, "utc");
    }
}

async function copyMarkdown() {
    if (markdownText.value) {
        await copyText(markdownText.value, "markdown");
    }
}
</script>

<style scoped>
#summary {
    font-size: 0.8em;
}

#summary-table {
    overflow-x: auto;
    white-space: nowrap;
}

#summary-table th {
    padding: 0.3em 1em;
    text-align: right;
}

#summary-table td {
    padding: 0.3em 1em;
    /*text-align: right;*/
    font-family: Courier, monospace;
}

#summary-table .utc-time-zone td {
    font-weight: bold;
}

#isoString {
    white-space: nowrap;
    font-weight: bold;
    font-size: 1.5em;
    color: forestgreen;
}

#isoString.in-the-past {
    color: red;
}

.copy-controls {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-top: 1rem;
}

.copy-controls button {
    position: relative;
    min-height: 2.5rem;
    border: 1px solid #4b5563;
    border-radius: 0.35rem;
    background: white;
    color: #1f2937;
    cursor: pointer;
    padding: 0.55rem 0.9rem;
    font: inherit;
}

.copy-controls button.copied {
    color: #15803d;
}

.visually-hidden {
    visibility: hidden;
}

.copy-checkmark {
    position: absolute;
    inset: 0;
    display: grid;
    place-items: center;
    color: #15803d;
    font-size: 1.4rem;
    font-weight: bold;
}

.copy-checkmark::before {
    content: "\2713";
}

.copy-controls button:hover:not(:disabled) {
    background: #eff6ff;
    border-color: #2563eb;
}

.copy-controls button:focus-visible {
    outline: 3px solid rgba(37, 99, 235, 0.35);
    outline-offset: 2px;
}

.copy-controls button:disabled {
    border-color: #d1d5db;
    background: #f3f4f6;
    color: #9ca3af;
    cursor: not-allowed;
}

.copy-error {
    color: #b91c1c;
    margin-top: 0.75rem;
}

@media screen and (min-width: 700px) {
    #summary {
        font-size: 1em;
    }
}
</style>
