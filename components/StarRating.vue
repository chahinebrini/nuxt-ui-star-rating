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
            :aria-label="interactive ? `${i} star${i > 1 ? 's' : ''}` : undefined"
            :tabindex="interactive ? 0 : undefined"
            @click="interactive && emit('update:modelValue', i)"
            @keydown.enter.space.prevent="interactive && emit('update:modelValue', i)"
            @mouseover="interactive && (hoverValue = i)"
        >
            <!-- Empty star (background layer) -->
            <UIcon
                name="heroicons:star-20-solid"
                :class="`absolute inset-0 ${sizeClasses.icon} ${emptyColor}`"
            />

            <!-- Filled star (clipped on top – supports fractional values) -->
            <div
                v-if="displayValue > i - 1"
                class="absolute inset-0 overflow-hidden"
                :style="{ width: `${Math.min(Math.max(displayValue - (i - 1), 0), 1) * 100}%` }"
            >
                <UIcon
                    name="heroicons:star-20-solid"
                    :class="`${sizeClasses.icon} ${filledColor}`"
                />
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import { computed, ref } from "vue";

export type StarSize = "xs" | "sm" | "md" | "lg" | "xl";

export interface StarRatingProps {
    /** Current value (read-only mode). Supports fractional values like 3.7. */
    value?: number;
    /** Bound value (interactive / v-model mode). */
    modelValue?: number;
    /** Maximum number of stars. Default: 5 */
    max?: number;
    /** Size of the stars. Default: "md" */
    size?: StarSize;
    /** Enable click and hover interaction (v-model). Default: false */
    interactive?: boolean;
    /** TailwindCSS class for filled stars. */
    filledColor?: string;
    /** TailwindCSS class for empty stars. */
    emptyColor?: string;
    /** Accessible label for the group. Default: "Star rating" */
    ariaLabel?: string;
}

const props = withDefaults(defineProps<StarRatingProps>(), {
    modelValue: 0,
    value: 0,
    max: 5,
    size: "md",
    interactive: false,
    filledColor: "text-yellow-400 dark:text-yellow-500",
    emptyColor: "text-gray-200 dark:text-gray-600",
    ariaLabel: "Star rating",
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
</script>
