<template>
    <!-- <h1>Documentation</h1> -->

    <p>
        Deciding meeting time across time zones can be a
        <a href="https://anders.nemonisimors.com/timeZones">challenging task</a>, and it may be hard
        to understand how it affects the different participants.
    </p>

    <p>This colorful tool will help you understand and visualize many of these uncertainties.</p>

    <p>
        The <em>decision table</em> shows 24 slots with offset hours relative to the selected local
        time zone. When hovering over the cells in the decision table, the corresponding column is
        marked and the values in the summary table are updated accordingly. By clicking on a cell,
        the column is locked and the summary table will show the selected values. The hovering
        effect will be disabled until you click on the locked column to unlock.
    </p>

    <p>
        The <em>summary table</em> displays the decided time slot in a compact format. The most
        valuable information and the value that should be communicated is probably the "ISO string
        as Zulu (UTC)". There are convenience indicators for the selected time slot, and the summary
        table can be copied to the clipboard.
    </p>

    <p>
        The <em>convenience indicator</em> will help you to understand how "good" your current
        selection is.
    </p>

    <p>
        Clicking a time zone identifier in the decision table will set that time zone as the local
        time zone. The decision table will be updated accordingly.
    </p>

    <p>
        The <em>Keep local only</em> button will remove all additional time zones except the
        selected local time zone.
    </p>

    <p>
        The <a href="https://anders.nemonisimors.com/currentTime">UTC</a> row can be hidden, by
        toggling the <em>Include UTC</em> checkbox.
    </p>

    <p>
        There are a total of {{ timeZoneAreaLocationIdentifiers.length }} time zone identifiers that
        you can choose from.
    </p>

    <p>In the tables, the time zones are sorted on offset values.</p>

    <!--
  <p>
    As always, the <a href="https://anders.nemonisimors.com/currentTime">UTC</a> row will never be hidden, since it is so important and valuable.
  </p>
-->

    <p>
        The default is to show the local date for <em>tomorrow</em> in <em>your</em> local time
        zone.
    </p>

    <p>
        The convenience indicator and the summary table are hidden until you hover over a time slot
        in the decision table, or click on a time slot to lock it.
    </p>

    <h2>Start minute</h2>

    <p>
        The <em>Start minute</em> input field allows you to set the start minute for all 24 hourly
        slots. The default value is <code>0</code>, which means that the slots will be on the hour.
        If you set the value to <code>30</code>, the slots will be at half past the hour, and so
        forth.
    </p>

    <p>
        The <em>Start minute</em> is calculated relative to the selected <em>Local time zone</em>.
        For example, if you select the local time zone <code>Europe/Stockholm</code> and set the
        start minute to <code>30</code>, the slots will be at half past the hour in Stockholm time.
        The other time zones will be calculated accordingly, which may result in some time zones
        having slots at 15 or 45 minutes past the hour, depending on their offset from Stockholm
        time.
    </p>

    <h2>Colors</h2>

    <p>Different background colors are used to indicate the different (local) time slots:</p>

    <ul>
        <li>
            <span class="really-bad convenience-indicator">&nbsp;</span>
            Really bad
        </li>
        <li>
            <span class="bad convenience-indicator">&nbsp;</span>
            Bad
        </li>
        <li>
            <span class="okay convenience-indicator">&nbsp;</span>
            Okay
        </li>
        <li>
            <span class="good convenience-indicator">&nbsp;</span>
            Good
        </li>
        <li>
            <span class="in-the-past convenience-indicator">&nbsp;</span>
            In the past
        </li>
    </ul>

    <p>There are also some other background colors used:</p>

    <ul>
        <li>
            <span class="current-local-time-zone convenience-indicator">&nbsp;</span>
            The currently selected local time zone
        </li>
        <li>
            <span class="utc-time-zone convenience-indicator">&nbsp;</span>
            The almighty <a href="https://anders.nemonisimors.com/currentTime">UTC</a> time zone
        </li>
        <li>
            <span class="hovering convenience-indicator">&nbsp;</span>
            Hovered column in decision table
        </li>
    </ul>

    <h2>Convenience indicator</h2>

    <p>The convenience indicator use colors to inform about how "good" your selection is.</p>

    <p>
        The convenience indicator updates when you hover over the decision table. If a time slot is
        selected, the indicator will show the convenience indicator for that slot.
    </p>

    <h3>Weighted indicator</h3>

    <p>
        There is also a <em>weighted percentage indicator</em> that can help you in your decision.
    </p>

    <p>
        The weight factors are: 4 for good values, 2 for okay values, 1 for bad values and 0 for
        really bad values. So, the weighted value formula would be something like
        <code>4 &times; good + 2 &times; okay + 1 &times; bad + 0 &times; reallyBad</code>.
    </p>

    <p>
        If you have N time zones, a perfect value would be <code>4 &times; N</code>, i.e. all the
        selected values are good values.
    </p>

    <p>
        The displayed weighted indicator will be the percentage ratio between the weighted value and
        the perfect value.
    </p>

    <p>
        A potential maximum for the weighted indicator is also displayed. This value is the best
        that you can achieve among the 24 slots. Sometimes this can be achieved by several different
        selections and sometimes only one selection will fulfill this.
    </p>

    <p class="note">
        Note: A value of 100% will be really good to achieve. A value above 60% would probably be
        okay. A value below 40% would probably be miserable for many.
    </p>

    <p class="note">
        Note: UTC is included in the weighted calculations if it is among the listed time zones.
    </p>

    <p class="note">
        Note: Just because a time slot has a high weighted indicator, it does not mean that it is
        the best choice. It may be that the time zones with really bad values are the locations with
        the most participants, or the most important participants, which may make the selection
        unacceptable.
    </p>

    <h2>Copy buttons</h2>

    <p>
        There are two buttons that will copy the selected time slot in different formats into your
        clipboard.
    </p>

    <p>
        The copy buttons are only enabled when a time slot is selected/locked. You can unlock a time
        slot by clicking on the selected column again (which enables dynamic updates from hovering),
        or by clicking (and locking) on another column.
    </p>

    <h3>Copy UTC time</h3>

    <p>
        The <em>Copy UTC time</em> button allows you to copy the UTC time for the selected slot. For
        example:
    </p>

    <pre>2027-01-14T10:00Z</pre>

    <h3>Copy Markdown</h3>

    <p>
        The <em>Copy Markdown</em> button allows you to copy the selected slot in Markdown format,
        to easily share it. For example:
    </p>

    <pre>
## Meeting time

**UTC:** `2027-01-14T10:00Z`

| Time zone   | Local time       | UTC offset |
| ----------- | ---------------- | ---------- |
| Tokyo       | Thu 14 Jan 19:00 | +09:00     |
| Perth       | Thu 14 Jan 18:00 | +08:00     |
| Helsinki    | Thu 14 Jan 12:00 | +02:00     |
| Stockholm   | Thu 14 Jan 11:00 | +01:00     |
| UTC         | Thu 14 Jan 10:00 | +00:00     |
| London      | Thu 14 Jan 10:00 | +00:00     |
| New York    | Thu 14 Jan 05:00 | -05:00     |
| Los Angeles | Thu 14 Jan 02:00 | -08:00     |
    </pre>

    <h2>Daylight saving time</h2>

    <p>
        When <em>daylight saving time</em> (DST) is currently used for a time zone, it is indicated
        with a "&starf;" symbol.
    </p>

    <p class="note">
        Note: When two locations are using daylight saving time, it does not necessarily mean that
        they are using it at the same time. You have to be aware that the time difference can be
        <a href="https://anders.nemonisimors.com/timeZones#time-difference-between-two-places"
            >more or less than expected</a
        >, even if the two locations are in the same country.
    </p>

    <h3>DST switches</h3>

    <p>
        If the date displayed contains an actual DST transition, a blinking "&starf;!" is used as
        warning. The local time slots will probably look strange, either they miss a value, at
        "spring forward", or they will contain duplicates, at "fall back". The offset will of course
        also change at some (random) point during this date.
    </p>

    <p class="note">
        Note: If you have an eye for details, you will also notice that you will not be able to
        select hour 23 under some circumstances, but I will leave that problem as an exercise for
        you to think about and as a reminder of the
        <a href="https://anders.nemonisimors.com/timeZones#daylight-saving-time">DST craziness</a>.
    </p>

    <h2>Convenience link</h2>

    <p>
        The current configuration creates a dynamic link for your convenience. You can bookmark this
        link for easy access to the values for time zones that you most often use.
    </p>

    <h3>URL parameters</h3>

    <dl>
        <dt>tzLocal</dt>
        <dd>The local time zone identifier.</dd>

        <dt>tz</dt>
        <dd>A list of additional time zone identifiers.</dd>

        <dt>includeUtc</dt>
        <dd>
            Boolean indicating if UTC should be included among the time zones. Default value is
            <code>true</code>.
        </dd>
    </dl>

    <h3>Examples</h3>

    <p>
        The following shows Perth, London and Los Angeles, with Perth as selected local time zone:
    </p>

    <a
        href="https://anders.nemonisimors.com/projects/meetingTime/?tzLocal=Australia/Perth&tz=Europe/London&tz=America/Los_Angeles&tz=Australia/Perth"
    >
        <code>
            https://anders.nemonisimors.com/projects/meetingTime/?tzLocal=Australia/Perth&tz=Europe/London&tz=America/Los_Angeles&tz=Australia/Perth
        </code>
    </a>

    <p>The same as above, but excluding the UTC time zone:</p>

    <a
        href="https://anders.nemonisimors.com/projects/meetingTime/?includeUtc=false&tzLocal=Australia/Perth&tz=Europe/London&tz=America/Los_Angeles&tz=Australia/Perth"
    >
        <code>
            https://anders.nemonisimors.com/projects/meetingTime/?includeUtc=false&tzLocal=Australia/Perth&tz=Europe/London&tz=America/Los_Angeles&tz=Australia/Perth
        </code>
    </a>

    <p>The following shows London, Stockholm and Helsinki, with UTC as selected local time zone:</p>

    <a
        href="https://anders.nemonisimors.com/projects/meetingTime/?tzLocal=UTC&tz=Europe/London&tz=Europe/Stockholm&tz=Europe/Helsinki"
    >
        <code>
            https://anders.nemonisimors.com/projects/meetingTime/?tzLocal=UTC&tz=Europe/London&tz=Europe/Stockholm&tz=Europe/Helsinki
        </code>
    </a>

    <p>The following shows Los Angeles and Sydney, with UTC as selected local time zone:</p>

    <a
        href="https://anders.nemonisimors.com/projects/meetingTime/?tzLocal=UTC&tz=America/Los_Angeles&tz=Australia/Sydney"
    >
        <code>
            https://anders.nemonisimors.com/projects/meetingTime/?tzLocal=UTC&tz=America/Los_Angeles&tz=Australia/Sydney
        </code>
    </a>

    <p>The following shows Stockholm and Denver, with Stockholm as selected local time zone:</p>

    <a
        href="https://anders.nemonisimors.com/projects/meetingTime/?tzLocal=Europe/Stockholm&tz=America/Denver&tz=Europe/Stockholm"
    >
        <code>
            https://anders.nemonisimors.com/projects/meetingTime/?tzLocal=Europe/Stockholm&tz=America/Denver&tz=Europe/Stockholm
        </code>
    </a>

    <p>The same as above, but excluding the UTC time zone:</p>

    <a
        href="https://anders.nemonisimors.com/projects/meetingTime/?includeUtc=false&tzLocal=Europe/Stockholm&tz=America/Denver&tz=Europe/Stockholm"
    >
        <code>
            https://anders.nemonisimors.com/projects/meetingTime/?includeUtc=false&tzLocal=Europe/Stockholm&tz=America/Denver&tz=Europe/Stockholm
        </code>
    </a>

    <h2>About</h2>

    <p>The <em>NNM Meeting time across time zones</em> tool was originally created in July 2021.</p>

    <p>
        The ideas came from the
        <a href="https://tc39.es/proposal-temporal/docs/">Temporal</a> proposal and especially the
        section
        <a
            href="https://tc39.es/proposal-temporal/docs/cookbook.html#book-a-meeting-across-time-zones"
            >Book a meeting across time zones</a
        >. Since <em>Temporal</em> was not released in July 2021,
        <a href="https://moment.github.io/luxon">Luxon</a> (currently version <var>3.7.2</var>) is
        used instead to handle the otherwise error-prone date and time calculations. Now that
        Temporal is officially released, the underlying code may be refactored to remove the
        dependency on Luxon.
    </p>

    <p>
        <a href="https://vuejs.org">Vue</a> (version <var>{{ version }}</var
        >) is used.
    </p>

    <p>
        Source code available at
        <a href="https://github.com/epursimuove/meeting-time-across-time-zones-vue">GitHub</a>.
    </p>

    <h3>Changelog</h3>

    <ul>
        <li>Version <var>1.7.0</var>, released 2026-12-29.</li>
        <!-- <li>Version <var>1.6.3</var>, released 2026-05-10.</li> -->
        <!-- <li>Version <var>1.6.2</var>, released 2025-11-23.</li> -->
        <!-- <li>Version <var>1.6.1</var>, released 2025-08-20.</li> -->
        <li>Version <var>1.6.0</var>, released 2025-08-19.</li>
        <li>Version <var>1.5.0</var>, released 2025-08-18.</li>
        <li>Version <var>1.4.0</var>, released 2025-06-05.</li>
        <li>Version <var>1.3.0</var>, released 2025-02-07.</li>
        <!-- <li>Version <var>1.2.7</var>, released 2025-02-07.</li> -->
        <!-- <li>Version <var>1.2.6</var>, released 2024-10-05.</li> -->
        <!-- <li>Version <var>1.2.5</var>, released 2024-07-07.</li> -->
        <!-- <li>Version <var>1.2.4</var>, released 2024-06-16.</li> -->
        <!-- <li>Version <var>1.2.3</var>, released 2024-03-17.</li> -->
        <!-- <li>Version <var>1.2.2</var>, released 2023-07-22.</li> -->
        <!-- <li>Version <var>1.2.1</var>, released 2023-01-24.</li> -->
        <li>Version <var>1.2.0</var>, released 2022-06-19.</li>
        <!--    <li>-->
        <!--      Version <var>1.1.6</var>, released 2022-02-12.-->
        <!--    </li>-->
        <li>Version <var>1.1.0</var>, released 2021-08-25.</li>
        <!--    <li>-->
        <!--      Version <var>1.0.3</var>, released 2021-08-21.-->
        <!--    </li>-->
        <!--    <li>-->
        <!--      Version <var>1.0.2</var>, released 2021-08-19.-->
        <!--    </li>-->
        <!--    <li>-->
        <!--      Version <var>1.0.1</var>, released 2021-08-18.-->
        <!--    </li>-->
        <li>Version <var>1.0.0</var>, released 2021-07-29.</li>
    </ul>

    <h2>Feedback</h2>

    <p>
        Feedback is always appreciated. If you have questions, suggestions for improvements, find
        errors, please see the contact details at
        <a href="https://anders.nemonisimors.com/information">information</a> page.
    </p>

    <h2>References</h2>

    <ul>
        <li>
            <a href="https://anders.nemonisimors.com/timeZones">Time zones - to be or not to be?</a
            >, especially the sections:
            <ul>
                <li>
                    <a href="https://anders.nemonisimors.com/timeZones#okay-to-call-friend"
                        >How can I know if it is okay to call my friend on the other side of the
                        globe?</a
                    >
                </li>
                <li>
                    <a
                        href="https://anders.nemonisimors.com/timeZones#schedule-meetings-around-the-globe"
                        >How can I schedule meetings with participants around the globe?</a
                    >
                </li>
                <li>
                    <a
                        href="https://anders.nemonisimors.com/timeZones#times-and-dates-in-the-future"
                        >Times and dates in the future</a
                    >
                </li>
                <li>
                    <a
                        href="https://anders.nemonisimors.com/timeZones#time-difference-between-two-places"
                        >Time difference between two places</a
                    >
                </li>
            </ul>
        </li>

        <li>
            <a href="https://anders.nemonisimors.com/projects/timeZones">NNM Time zones</a>
        </li>

        <li>
            <a href="https://anders.nemonisimors.com/currentTime">Current time</a>
        </li>

        <li>
            <a href="https://anders.nemonisimors.com/projects/constantTime">Constant time</a>
        </li>

        <li>
            <a href="https://anders.nemonisimors.com/projects/temporal">Timestamp magician</a>
        </li>
    </ul>

    <h2>Disclaimer</h2>

    <p>
        Since we are handling (future) times, dates, time zones, daylight saving times, etc, there
        may be
        <a href="https://anders.nemonisimors.com/timeZones">confusion and errors</a> involved. In
        particular, we have the problem that solar noon and noon may be many hours apart in some
        time zones, the problem with holidays in a particular time zone, local times not fixed to
        the timeline, areas using offsets of 30 or 45 minutes, the problem with DST switches and
        other complex edge cases. Therefore, no guarantees are promised and no liabilities for
        errors.
    </p>
</template>

<script setup>
import { version } from "vue";
import { timeZoneAreaLocationIdentifiers } from "../timeZones";
</script>

<style scoped>
.convenience-indicator {
    display: inline-block;
    width: 1.2em;
    height: 1.2em;
    /*vertical-align: text-bottom;*/
}
</style>
