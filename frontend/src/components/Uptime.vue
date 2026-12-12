<template>
    <span :class="className">{{ statusName }}</span>
</template>

<script>
import { statusColor, statusNameShort } from "../../../common/util-common";

export default {
    props: {
        stack: {
            type: Object,
            default: null,
        },
        fixedWidth: {
            type: Boolean,
            default: false,
        },
    },

    computed: {
        uptime() {
            return this.$t("notAvailableShort");
        },

        color() {
            return statusColor(this.stack?.status);
        },

        statusName() {
            return this.$t(statusNameShort(this.stack?.status));
        },

        className() {
            // Tone classes are mapped to the AutoLog status palette in the styles below.
            let className = `badge status-pill tone-${this.color}`;

            if (this.fixedWidth) {
                className += " fixed-width";
            }
            return className;
        },
    },
};
</script>

<style lang="scss" scoped>
.badge {
    min-width: 62px;
}

// statusColor() (common/, shared with the backend) returns Bootstrap colour names.
// Map them to tones: running -> success, exited -> danger, created -> muted, other -> outline.
.status-pill {
    display: inline-block;
    border: 1px solid transparent;
    border-radius: var(--radius-xs);
    padding: 2px 6px;
    font-size: 11px;
    font-weight: 500;
    line-height: 16px;
    text-align: center;
    vertical-align: middle;
}

.tone-primary,
.tone-success {
    color: var(--success);
    background-color: color-mix(in srgb, var(--success) 10%, transparent);
    border-color: color-mix(in srgb, var(--success) 30%, transparent);
}

.tone-danger {
    color: var(--destructive);
    background-color: color-mix(in srgb, var(--destructive) 10%, transparent);
    border-color: color-mix(in srgb, var(--destructive) 30%, transparent);
}

.tone-warning {
    color: var(--warning);
    background-color: color-mix(in srgb, var(--warning) 10%, transparent);
    border-color: color-mix(in srgb, var(--warning) 30%, transparent);
}

.tone-dark {
    color: var(--muted-foreground);
    background-color: var(--muted);
    border-color: var(--border);
}

.tone-secondary {
    color: var(--muted-foreground);
    background-color: transparent;
    border-color: var(--input);
}

.fixed-width {
    width: 62px;
    overflow: hidden;
    text-overflow: ellipsis;
}
</style>
