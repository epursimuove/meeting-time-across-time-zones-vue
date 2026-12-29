<template>
    <header>
        <div>
            <a href="./">
                <img
                    :src="favicon"
                    alt="Favicon for NNM Meeting time across time zones"
                    width="32"
                    height="32"
                />
            </a>
        </div>

        NNM Meeting time across time zones
        <small
            ><var>{{ appVersion }}</var></small
        >
    </header>

    <Configuration
        v-model:allTimeZones="allTimeZones"
        v-model:localTimeZoneIdentifier="localTimeZoneIdentifier"
        v-model:additionalTimeZoneIdentifiers="additionalTimeZoneIdentifiers"
        v-model:currentLocalDate="localDate"
        v-model:startMinute="startMinute"
        v-model:includeUtc="includeUtc"
    />

    <!--  {{ now.toISO() }}-->
    <!--  {{ startTime.toISO() }}-->

    <h1>Meeting time across {{ actualTimeZones.length }} time zones</h1>

    <p>
        <a :href="convenienceLink"> Convenience link </a>
    </p>

    <div class="table-and-indicator">
        <Table
            :timeZones="actualTimeZones"
            :currentLocalDate="localDate"
            :currentLocalTimeZoneIdentifier="localTimeZoneIdentifier"
            :startTime="startTime"
            @hovered-column="handleHoveredColumn"
            @locked-column="handleLockedColumn"
            @use-local-time-zone="handleUseLocalTimeZone"
        />

        <InformationBar
            v-if="hoveredColumnIndex !== null || lockedColumnIndex !== null"
            :time-zones="actualTimeZones"
            :startTime="startTime"
            :columnIndex="hoveredColumnIndex"
        />

        <p v-else class="selection-hint">
            Hover over a time slot to preview it, or click a slot to lock it.
        </p>
    </div>

    <Summary
        v-if="hoveredColumnIndex !== null || lockedColumnIndex !== null"
        :timeZones="actualTimeZones"
        :currentLocalTimeZoneIdentifier="localTimeZoneIdentifier"
        :startTime="startTime"
        :columnIndex="hoveredColumnIndex"
        :lockedColumnIndex="lockedColumnIndex"
    />

    <details class="documentation-block">
        <summary>Documentation</summary>
        <Documentation />
    </details>

    <Footer />
</template>

<script setup>
import Table from "./Table.vue";
import { DateTime, Settings } from "luxon";
import { computed, onMounted, ref, watch } from "vue";
import Footer from "./Footer.vue";
import Summary from "./Summary.vue";
import Documentation from "./Documentation.vue";
import Configuration from "./Configuration.vue";
import { appVersion } from "../util.js";
import {
    timeZoneAreaLocationIdentifiers,
    exampleSubsetOfTimeZoneAreaLocationIdentifiers,
} from "../timeZones.js";
import favicon from "/favicon-meeting-time.svg";
import InformationBar from "./InformationBar.vue";

Settings.defaultLocale = "en-GB";

const useManyTimeZones = true;

const wrapWithId = (id) => {
    return {
        id: id,
    };
};

const timeZones = useManyTimeZones
    ? timeZoneAreaLocationIdentifiers.map(wrapWithId)
    : exampleSubsetOfTimeZoneAreaLocationIdentifiers.map(wrapWithId);

const defaultTimeZones = [
    "UTC",
    "Europe/London",
    "Europe/Helsinki",
    "America/New_York",
    "America/Los_Angeles",
    "Asia/Tokyo",
    "Australia/Perth",
];

const now = DateTime.now().plus({ days: 1 });
// .setZone(localTimeZoneIdentifier.value);
// const startTime = now.startOf("day");

const localTimeZoneIdentifier = ref(null);
const additionalTimeZoneIdentifiers = ref([]);
const localDate = ref(now.toISODate());
const startMinute = ref(0);
const includeUtc = ref(true);

const startTime = computed(() =>
    DateTime.fromISO(localDate.value, { zone: localTimeZoneIdentifier.value })
        .startOf("day")
        .plus({ minutes: startMinute.value }),
);

const allTimeZones = computed(() =>
    timeZones
        // .filter(({id}) => Math.random() > 0.5 || id === "UTC" || id === localTimeZoneIdentifier.value)
        .map(enhance)
        .sort(compareAlphabetically),
);

// const allTimeZonesTest = ref([]);

const actualTimeZones = computed(() =>
    allTimeZones.value
        .filter(
            ({ id }) =>
                (additionalTimeZoneIdentifiers.value.includes(id) && id !== "UTC") ||
                /*localTimeZoneIdentifier.value === id ||*/ (includeUtc.value && id === "UTC"),
        )
        .sort(compareOffset)
        .reverse(),
);

// TODO LIGGER I CONFIGURATION TABORT
// const allTimeZonesExceptUtc = computed(() => allTimeZones.value
//     .filter(({id}) => id !== "UTC"));

const hoveredColumnIndex = ref(null);

const lockedColumnIndex = ref(null);

// function updateAllTimeZones(allTimeZones) {
//   console.log('TESTAR allTimeZones', allTimeZones);
//   const allTimeZonesEnhanced = allTimeZones
//       .map(enhance)
//       .sort(compareAlphabetically);
//
//   allTimeZonesTest.value = allTimeZonesEnhanced;
// }

watch(localTimeZoneIdentifier, (newLocalTimeZoneIdentifier) => {
    if (!additionalTimeZoneIdentifiers.value.includes(newLocalTimeZoneIdentifier)) {
        additionalTimeZoneIdentifiers.value.push(newLocalTimeZoneIdentifier);
    }
});

const convenienceLink = computed(() => {
    const url = location.origin + location.pathname;
    const tzLocal = `tzLocal=${localTimeZoneIdentifier.value}`;
    const tz = additionalTimeZoneIdentifiers.value.map((tzId) => `tz=${tzId}`);

    const queryParameters = includeUtc.value
        ? `?${[tzLocal, ...tz].join("&")}`
        : `?${["includeUtc=false", tzLocal, ...tz].join("&")}`;

    return `${url}${queryParameters}`;
});

const getQueryParameters = (location) => {
    const queryParameters = new URL(location).searchParams;
    const localTimeZone = queryParameters.get("tzLocal");
    const tzIdentifiers = queryParameters.getAll("tz");
    const includeUtcQueryParam = queryParameters.get("includeUtc");

    return {
        tzLocal: localTimeZone,
        tz: tzIdentifiers,
        includeUtc: includeUtcQueryParam,
    };
};

onMounted(() => {
    // console.log('onMounted');

    const queryParameters = getQueryParameters(location);

    const localTimeZoneIdentifierFromUser = queryParameters.tzLocal;
    const additionalTimeZoneIdentifiersFromUser = queryParameters.tz;
    const includeUtcFromUser = queryParameters.includeUtc;

    if (localTimeZoneIdentifierFromUser) {
        localTimeZoneIdentifier.value = localTimeZoneIdentifierFromUser;
    } else {
        localTimeZoneIdentifier.value = now.zoneName;
    }

    if (additionalTimeZoneIdentifiersFromUser.length > 0) {
        additionalTimeZoneIdentifiers.value = additionalTimeZoneIdentifiersFromUser;
    } else {
        additionalTimeZoneIdentifiers.value = [...defaultTimeZones, now.zoneName];
    }

    if (includeUtcFromUser && includeUtcFromUser === "false") {
        includeUtc.value = false;
    }
});

const prettifyTimeZoneIdentifier = (timeZoneIdentifier) => {
    if (timeZoneIdentifier.includes("/")) {
        const parts = timeZoneIdentifier.split("/");
        const prettified = parts[parts.length - 1].replaceAll("_", " ");
        return prettified;
    }
    return timeZoneIdentifier;
};

const enhance = ({ id }) => {
    return {
        id,
        prettyId: prettifyTimeZoneIdentifier(id),
        startTimeForCurrentTimeZone: startTime.value.setZone(id),
    };
};

const compareOffset = (a, b) => {
    const offsetA = a.startTimeForCurrentTimeZone.offset;
    const offsetB = b.startTimeForCurrentTimeZone.offset;
    return offsetA - offsetB;
};

const compareAlphabetically = (a, b) => {
    const prettyIdA = a.prettyId;
    const prettyIdB = b.prettyId;
    if (prettyIdA < prettyIdB) {
        return -1;
    }
    if (prettyIdA > prettyIdB) {
        return 1;
    }
    return 0;
};

function handleHoveredColumn(columnIndex) {
    hoveredColumnIndex.value = columnIndex;
}

function handleLockedColumn(columnIndex) {
    lockedColumnIndex.value = columnIndex;
}

function handleUseLocalTimeZone(timeZoneIdentifier) {
    if (timeZoneIdentifier === localTimeZoneIdentifier.value) {
        return;
    }

    lockedColumnIndex.value = null;
    localTimeZoneIdentifier.value = timeZoneIdentifier;
}
</script>

<style scoped>
header {
    /*background-color: black;*/
    /*color: darkorange;*/
    /*padding: 0.3em;*/
    margin-top: 1rem;
    font-size: 1.2em;
    font-weight: bold;
}

small {
    color: gray;
}

.documentation-block {
    margin-top: 2rem;

    & > summary {
        cursor: pointer;
        font-size: 1.1em;
        font-weight: bold;
        margin-top: 1.5em;

        &:focus-visible {
            outline: 3px solid rgba(37, 99, 235, 0.35);
            outline-offset: 3px;
        }
    }

    &[open] > summary {
        margin-bottom: 1rem;
    }
}

.table-and-indicator {
    width: fit-content;
    max-width: 100%;
}

.selection-hint {
    margin: 1.5rem 0;
    color: #999;
    &::before {
        content: "💡 ";
    }
}

@media screen and (min-width: 800px) {
    header {
        font-size: 2.2em;
    }
}
</style>
