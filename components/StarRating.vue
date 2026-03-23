<template>
    <div
        role="group"
        :aria-label="ariaLabel"
        class="inline-flex gap-1"
        :class="{ 'cursor-pointer': interactive }"
        @mouseleave="interactive && (hoverValue = 0)"
    >
        <div
            v-for="i in max"
            :key="`star-${i}`"
            class="relative"
            :style="{ width: sizeClasses.container, height: sizeClasses.container }"
            :role="interactive ? 'button' : undefined"
            :aria-label="interactive ? `${i} ${icon.split(':').pop()} ${i > 1 ? 'items' : 'item'}` : undefined"
            :tabindex="interactive ? 0 : undefined"
            @click="interactive && emit('update:modelValue', i)"
            @keydown.enter.space.prevent="interactive && emit('update:modelValue', i)"
            @mouseover="interactive && (hoverValue = i)"
        >
            <!-- Empty icon (background layer) -->
            <UIcon
                :name="icon"
                :class="[`absolute inset-0 ${sizeClasses.icon}`, emptyColorClass]"
                :style="emptyColorStyle"
            />

            <!-- Filled icon (clipped on top – supports fractional values) -->
            <div
                v-if="displayValue > i - 1"
                class="absolute inset-0 overflow-hidden"
                :style="{ width: `${Math.min(Math.max(displayValue - (i - 1), 0), 1) * 100}%` }"
            >
                <UIcon
                    :name="icon"
                    :class="[sizeClasses.icon, filledColorClass]"
                    :style="filledColorStyle"
                />
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import { computed, ref } from "vue";

export type StarSize = "xs" | "sm" | "md" | "lg" | "xl";

/** NuxtUI semantic color tokens */
export type NuxtUIColor =
    | "primary" | "secondary" | "success" | "warning" | "error" | "info"
    | "neutral";

export interface StarRatingProps {
    /** Current value (read-only mode). Supports fractional values like 3.7. */
    value?: number;
    /** Bound value (interactive / v-model mode). */
    modelValue?: number;
    /** Maximum number of items. Default: 5 */
    max?: number;
    /** Size. Default: "md" */
    size?: StarSize;
    /** Enable click and hover interaction (v-model). Default: false */
    interactive?: boolean;
    /**
     * Any Iconify icon name, e.g. "heroicons:star-20-solid", "heroicons:heart-solid",
     * "heroicons:fire-solid", "ph:thumbs-up-fill". Default: "heroicons:star-20-solid"
     */
    icon?: string;
    /**
     * Color for filled icons.
     * Accepts:
     *   - NuxtUI token: "primary" | "secondary" | "success" | "warning" | "error"
     *   - Tailwind class: "text-yellow-400 dark:text-yellow-500"
     *   - HTML color: "#f59e0b" | "rgb(245,158,11)" | "gold"
     * Default: "text-yellow-400 dark:text-yellow-500"
     */
    filledColor?: string;
    /**
     * Color for empty icons.
     * Same format as filledColor.
     * Default: "text-gray-200 dark:text-gray-600"
     */
    emptyColor?: string;
    /** Accessible label for the group. Default: "Rating" */
    ariaLabel?: string;
}

const props = withDefaults(defineProps<StarRatingProps>(), {
    modelValue: 0,
    value: 0,
    max: 5,
    size: "md",
    interactive: false,
    icon: "heroicons:star-20-solid",
    filledColor: "text-yellow-400 dark:text-yellow-500",
    emptyColor: "text-gray-200 dark:text-gray-600",
    ariaLabel: "Rating",
});

const emit = defineEmits<{
    "update:modelValue": [value: number];
}>();

const hoverValue = ref(0);

const sizeMap: Record<StarSize, { container: string; icon: string }> = {
    xs: { container: "14px", icon: "w-3.5 h-3.5" },
    sm: { container: "18px", icon: "w-4 h-4" },
    md: { container: "20px", icon: "w-5 h-5" },
    lg: { container: "28px", icon: "w-7 h-7" },
    xl: { container: "40px", icon: "w-10 h-10" },
};

const sizeClasses = computed(() => sizeMap[props.size ?? "md"]);

const displayValue = computed(() =>
    props.interactive
        ? hoverValue.value || props.modelValue
        : props.value
);

/** NuxtUI CSS variable map */
const nuxtUIColorMap: Record<string, string> = {
    primary:   "var(--ui-primary)",
    secondary: "var(--ui-secondary)",
    success:   "var(--ui-success)",
    warning:   "var(--ui-warning)",
    error:     "var(--ui-error)",
    info:      "var(--ui-info)",
    neutral:   "var(--ui-neutral)",
};

/**
 * Detects whether a string is a raw CSS color value (hex, rgb, named color, CSS var)
 * rather than a Tailwind class.
 */
function isRawColor(val: string): boolean {
    return (
        val.startsWith("#") ||
        val.startsWith("rgb") ||
        val.startsWith("hsl") ||
        val.startsWith("var(") ||
        // Single word without spaces = likely a named CSS color like "gold", "tomato"
        (/^[a-zA-Z]+$/.test(val) && val in nuxtUIColorMap === false && !val.startsWith("text-"))
    );
}

function resolveColor(val: string): { cssClass: string; cssStyle: Record<string, string> } {
    // NuxtUI token
    if (val in nuxtUIColorMap) {
        return { cssClass: "", cssStyle: { color: nuxtUIColorMap[val] } };
    }
    // Raw CSS color (hex, rgb, named color)
    if (isRawColor(val)) {
        return { cssClass: "", cssStyle: { color: val } };
    }
    // Tailwind class(es)
    return { cssClass: val, cssStyle: {} };
}

const filledResolved = computed(() => resolveColor(props.filledColor ?? "text-yellow-400 dark:text-yellow-500"));
const emptyResolved  = computed(() => resolveColor(props.emptyColor  ?? "text-gray-200 dark:text-gray-600"));

const filledColorClass = computed(() => filledResolved.value.cssClass);
const filledColorStyle = computed(() => filledResolved.value.cssStyle);
const emptyColorClass  = computed(() => emptyResolved.value.cssClass);
const emptyColorStyle  = computed(() => emptyResolved.value.cssStyle);
</script>
