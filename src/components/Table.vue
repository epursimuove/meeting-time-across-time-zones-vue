<template>
    <h2>Decision table</h2>

    <div class="meeting-time-across-time-zones">
        <p class="current-local-date-info">
            {{ startTime.toFormat("ccc d MMMM yyyy z ('UTC'ZZ)") }}
            <!--      {{currentLocalDate }}-->
            <!--      {{ currentLocalTimeZoneIdentifier }}-->
        </p>

        <div
            class="decision-table"
            :class="{ 'has-horizontal-scroll': hasHorizontalScroll }"
            @scroll.passive="handleDecisionTableScroll"
        >
            <table>
                <tbody>
                    <tr
                        v-for="(timeZone, index) in timeZones"
                        :key="timeZone.id"
                        :class="{
                            'utc-time-zone': timeZone.id === 'UTC',
                            'current-local-time-zone':
                                timeZone.id === currentLocalTimeZoneIdentifier,
                        }"
                    >
                        <td class="row-number">
                            {{ index + 1 }}
                        </td>

                        <TableHeader
                            :timeZone="timeZone"
                            :currentLocalTimeZoneIdentifier="currentLocalTimeZoneIdentifier"
                            @use-local-time-zone="handleUseLocalTimeZone"
                        />

                        <!--        <td>{{ timeZone.startTimeForCurrentTimeZone.offset }}</td>-->
                        <!--        <td>{{ timeZone.startTimeForCurrentTimeZone.hour }}</td>-->
                        <!--        <td>{{ timeZone.startTimeForCurrentTimeZone.day }}</td>-->
                        <!--        <td>{{ timeZone.startTimeForCurrentTimeZone.monthLong }}</td>-->

                        <template v-for="n in 24" :key="n">
                            <TableCell
                                :timeZone="timeZone"
                                :column="n - 1"
                                :hovering="hovering.get(timeZone.id)[n - 1]"
                                :locked="lockedColumnIndex === n - 1"
                                :startTime="startTime"
                                @mouseover="handleMouseOver(n - 1)"
                                @mouseout="handleMouseOut(n - 1)"
                                @click="handleColumnClick(n - 1)"
                            />
                            <!--      {{ n }}-->
                        </template>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
</template>

<script setup>
import { DateTime } from "luxon";
import TableCell from "./TableCell.vue";
import TableHeader from "./TableHeader.vue";
import { computed, ref, watch } from "vue";

const props = defineProps({
    timeZones: Array,
    // now: DateTime,
    // localDate: DateTime,
    startTime: DateTime,
    currentLocalDate: String,
    currentLocalTimeZoneIdentifier: String,
});

const emit = defineEmits(["hoveredColumn", "lockedColumn", "useLocalTimeZone"]);

const hovering = ref(buildMap(props.timeZones));
// const hovering = computed(() => buildMap(props.timeZones));

const lockedColumnIndex = ref(null);

const hasHorizontalScroll = ref(false);

function handleDecisionTableScroll(event) {
    hasHorizontalScroll.value = event.currentTarget.scrollLeft > 0;
}

watch(
    () => props.timeZones,
    (timeZones, previousTimeZones) => {
        hovering.value = buildMap(timeZones);
        lockedColumnIndex.value = null;
        emit("lockedColumn", null);
    },
);

function buildMap(timeZones) {
    const map = new Map();

    timeZones.forEach(({ id }) => {
        const columns = Array(24).fill(false);
        map.set(id, columns);
    });

    return map;
}

function handleMouseOut(hoveredColumn, mouseEvent) {
    setHoveringValuesForColumn(hoveredColumn, false);
}

function handleMouseOver(hoveredColumn, mouseEvent) {
    setHoveringValuesForColumn(hoveredColumn, true);
    if (lockedColumnIndex.value === null) {
        emit("hoveredColumn", hoveredColumn);
    }
}

function handleColumnClick(columnIndex) {
    if (lockedColumnIndex.value === columnIndex) {
        lockedColumnIndex.value = null;
    } else {
        lockedColumnIndex.value = columnIndex;
    }

    clearHoveringValues();

    if (lockedColumnIndex.value === null) {
        setHoveringValuesForColumn(columnIndex, true);
        emit("hoveredColumn", columnIndex);
    } else {
        setHoveringValuesForColumn(lockedColumnIndex.value, true);
        emit("hoveredColumn", lockedColumnIndex.value);
    }

    emit("lockedColumn", lockedColumnIndex.value);
}

const clearHoveringValues = () => {
    const mapIterator = hovering.value.values();

    for (const columns of mapIterator) {
        columns.fill(false);
    }
};

const setHoveringValuesForColumn = (column, value) => {
    const mapIterator = hovering.value.values();

    for (const columns of mapIterator) {
        columns[column] = value;
    }
};

function handleUseLocalTimeZone(timeZoneIdentifier) {
    emit("useLocalTimeZone", timeZoneIdentifier);
}
</script>

<style scoped>
.meeting-time-across-time-zones {
    font-size: 0.8rem;
}

.decision-table {
    overflow-x: auto;
    --row-number-column-width: 2rem;
}

.decision-table.has-horizontal-scroll :deep(.table-header) {
    box-shadow:
        inset -2px 0 rgba(0, 0, 0, 0.25),
        3px 0 5px -3px rgba(0, 0, 0, 0.4);
}

.current-local-date-info {
    font-family: Courier, monospace;
    font-size: 0.85rem;
}

.row-number {
    position: sticky;
    left: 0;
    z-index: 2;
    width: var(--row-number-column-width);
    min-width: var(--row-number-column-width);
    max-width: var(--row-number-column-width);
    box-sizing: border-box;
    padding: 0 0.25rem;
    text-align: center;
    color: #aaa;
    font-size: 0.8rem;
    background-color: white;
}

:deep(.table-header) {
    position: sticky;
    left: var(--row-number-column-width);
    z-index: 2;
    background-color: white;
}

:deep(.utc-time-zone .row-number),
:deep(.utc-time-zone .table-header) {
    background-color: var(--utc-time-zone-sticky-background);
}

:deep(.current-local-time-zone .row-number),
:deep(.current-local-time-zone .table-header) {
    background-color: var(--current-local-time-zone-sticky-background);
}

@media screen and (min-width: 700px) {
    .meeting-time-across-time-zones {
        font-size: 1em;
    }

    .current-local-date-info {
        font-size: 1.2rem;
        font-weight: bold;
    }
}
</style>
