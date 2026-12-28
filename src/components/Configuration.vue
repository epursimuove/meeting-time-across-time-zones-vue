<template>
    <h1>Configuration</h1>

    <form>
        <div>
            <label for="local-time-zone">Local time zone</label>
            <select
                id="local-time-zone"
                :value="localTimeZoneIdentifier"
                @input="emit('update:localTimeZoneIdentifier', $event.target.value)"
            >
                <option v-if="utcTimeZone" :value="utcTimeZone.id">
                    {{ utcTimeZone.prettyId }}
                </option>

                <optgroup v-for="group in timeZoneGroups" :key="group.region" :label="group.region">
                    <option
                        v-for="timeZone in group.timeZones"
                        :key="timeZone.id"
                        :value="timeZone.id"
                    >
                        {{ timeZone.optionLabel }}
                    </option>
                </optgroup>
            </select>
        </div>

        <div>
            <label for="additional-time-zones">Additional time zones</label>
            <select
                id="additional-time-zones"
                multiple="multiple"
                size="1"
                v-model="additionalTimeZoneIdentifiersWrapper"
            >
                <optgroup v-for="group in timeZoneGroups" :key="group.region" :label="group.region">
                    <option
                        v-for="timeZone in group.timeZones"
                        :key="timeZone.id"
                        :value="timeZone.id"
                    >
                        {{ timeZone.optionLabel }}
                    </option>
                </optgroup>
            </select>

            <button type="button" class="clear-time-zones-button" @click="keepLocalTimeZoneOnly">
                Keep local only
            </button>
        </div>

        <div>
            <label for="local-date">Local date</label>
            <input id="local-date" type="date" :value="currentLocalDate" @input="emitLocalDate" />
        </div>

        <div>
            <label for="start-minute">Start minute</label>
            <input
                id="start-minute"
                type="number"
                min="0"
                max="59"
                step="1"
                :value="startMinute"
                @input="emitStartMinute"
            />
            <small>Used for all 24 hourly slots (default: 0).</small>
        </div>

        <div>
            <label for="include-utc">Include UTC</label>
            <input id="include-utc" type="checkbox" :checked="includeUtc" @input="emitIncludeUtc" />
        </div>
    </form>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
    allTimeZones: Array,
    localTimeZoneIdentifier: String,
    additionalTimeZoneIdentifiers: Array,
    currentLocalDate: String,
    startMinute: Number,
    includeUtc: Boolean,
});

const emit = defineEmits([
    "update:localTimeZoneIdentifier",
    "update:additionalTimeZoneIdentifiers",
    "update:currentLocalDate",
    "update:startMinute",
    "update:includeUtc",
    // "allTimeZones",
]);

const allTimeZonesExceptUtc = computed(() => props.allTimeZones.filter(({ id }) => id !== "UTC"));

const groupTimeZones = (timeZones) => {
    const groupsByRegion = new Map();

    timeZones.forEach((timeZone) => {
        const [region, ...locationParts] = timeZone.id.split("/");
        const optionLabel = locationParts.map((part) => part.replaceAll("_", " ")).join(" - ");

        const group = groupsByRegion.get(region) ?? [];
        group.push({ ...timeZone, optionLabel });
        groupsByRegion.set(region, group);
    });

    return [...groupsByRegion.entries()]
        .sort(([regionA], [regionB]) => regionA.localeCompare(regionB))
        .map(([region, zones]) => ({
            region,
            timeZones: zones.sort((a, b) => a.optionLabel.localeCompare(b.optionLabel)),
        }));
};

const timeZoneGroups = computed(() => groupTimeZones(allTimeZonesExceptUtc.value));

const utcTimeZone = computed(() => props.allTimeZones.find(({ id }) => id === "UTC"));

const additionalTimeZoneIdentifiersWrapper = computed({
    get: () => props.additionalTimeZoneIdentifiers,
    set: (value) => {
        // console.log('value', value);
        emit("update:additionalTimeZoneIdentifiers", value);
    },
});

const keepLocalTimeZoneOnly = () => {
    const localTimeZone = props.localTimeZoneIdentifier;

    emit(
        "update:additionalTimeZoneIdentifiers",
        localTimeZone && localTimeZone !== "UTC" ? [localTimeZone] : [],
    );
};

const emitLocalDate = (event) => {
    const newLocalDate = event.target.value;

    if (newLocalDate) {
        emit("update:currentLocalDate", newLocalDate);
    }
};

const emitIncludeUtc = (event) => {
    const includeUtc = event.target.checked;

    emit("update:includeUtc", includeUtc);
};

const emitStartMinute = (event) => {
    const minute = event.target.valueAsNumber;

    if (Number.isInteger(minute) && minute >= 0 && minute <= 59) {
        emit("update:startMinute", minute);
    }
};

// function emitAllTimeZones() {
//   emit("allTimeZones", [{id: "UTC"}]); // TODO TESTAR LITE
// }
//
// onMounted(() => emitAllTimeZones());

// function foo(event) {
//   // console.log('event', event);
//   // console.log('event.target', event.target);
//   // console.log('event.currentTarget', event.currentTarget);
//   // console.log('event.target.value', event.target.value);
//   //
//   // console.log('props.additionalTimeZoneIdentifiers', props.additionalTimeZoneIdentifiers);
//
//   // const newValue = [...props.additionalTimeZoneIdentifiers, event.target.value];
//   const newValue = props.additionalTimeZoneIdentifiers;
//
//   emit('update:additionalTimeZoneIdentifiers', newValue);
// }
</script>

<style scoped>
form {
    display: flex;
    flex-direction: column;
    gap: 1em;
}

form div {
    display: flex;
    flex-direction: column;
}

label {
    font-weight: bold;
}

.clear-time-zones-button {
    align-self: flex-start;
    margin-block-start: 0.5rem;
    padding: 0.35rem 0.65rem;
    border: 1px solid #cbd5e1;
    border-radius: 0.35rem;
    background: white;
    color: #475569;
    font: inherit;
    font-size: 0.85rem;
    cursor: pointer;

    &:hover {
        background: #f1f5f9;
        border-color: #94a3b8;
    }

    &:focus-visible {
        outline: 3px solid rgba(37, 99, 235, 0.35);
        outline-offset: 2px;
    }
}

@media screen and (min-width: 700px) {
    form {
        flex-direction: row;
        flex-wrap: wrap;
        gap: 3em;
    }
}
</style>
