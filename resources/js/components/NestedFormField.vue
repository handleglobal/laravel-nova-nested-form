<template>
  <div
    class="relative"
    v-bind:class="
      shouldDisplay()
        ? 'nova-nested-form-with-content'
        : 'nova-nested-form-without-content'
    "
  >
    <help-text v-if="hasError" class="error-text mt-2 text-danger p-4">
      {{ firstError }}
    </help-text>

    <template v-if="shouldDisplay()">
      <div class="p-1 flex items-center justify-center w-100 add-form">
        <nested-form-add :field="field" />
      </div>

      <template v-if="field.children && field.children.length > 0">
        <card
          v-for="(child, childIndex) in field.children"
          :key="child.id || child.key"
          :class="{ 'overflow-hidden': field.panel && !index, blah: true }"
          v-bind:style="getStyle(childIndex)"
          :ref="`card-${childIndex}`"
        >
          <nested-form-header
            :child="child"
            :field="field"
            class="w-full"
          />

          <component
            :is="getComponentName(childField)"
            v-for="(childField, childFieldIndex) in child.fields"
            v-show="child.opened"
            :key="childFieldIndex"
            :conditions="conditions"
            :errors="errors"
            :field="childField"
            :index="childIndex"
            :parent-index="index"
            :resource-id="child.resourceId"
            :resource-name="field.resourceName"
            :show-help-text="childField.helpText != null"
            :via-resource="field.viaResource"
            :via-resource-id="field.viaResourceId"
            @file-deleted="$emit('file-deleted')"
          />
        </card>
      </template>

      <div v-else class="flex flex-col p-8 items-center justify-center">
        <p class="text-center my-4 font-bold text-80 text-xl">
          {{
            __("No related :pluralLabel yet.", {
              pluralLabel: field.pluralLabel,
            })
          }}
        </p>
      </div>
    </template>

    <div v-else class="flex flex-col p-8 items-center justify-center">
      <p class="text-center my-4 font-bold text-80 text-xl">
        {{
          __("You cannot add :pluralLabel.", { pluralLabel: field.pluralLabel })
        }}
      </p>
    </div>
  </div>
</template>

<script>
import {FormField, HandlesValidationErrors} from "laravel-nova";
import {reactive} from "vue";
import NestedFormAdd from "./NestedFormAdd";
import NestedFormHeader from "./NestedFormHeader";

export default {
  mixins: [FormField, HandlesValidationErrors],

  components: {
    NestedFormAdd,
    NestedFormHeader,
  },

  emits: ["file-deleted"],

  props: {
    resourceName: {
      type: String,
      required: true,
    },
    resourceId: {
      type: [String, Number],
      required: true,
    },
    field: {
      type: Object,
      required: true,
    },
    conditions: {
      type: Object,
      default: () => reactive({}),
    },
    index: {
      type: Number,
      required: true,
    },
    parentIndex: {
      type: Number,
    },
  },

  data() {
    return {
      localConditions: reactive({}),
    };
  },

  computed: {
    activeConditions() {
      return { ...this.conditions, ...this.localConditions };
    },
  },

  methods: {
    getStyle(index) {
      return index ? { borderRadius: 0 } : {};
    },

    /**
     * Fill the given FormData object with the field's internal value.
     */
    fill(formData) {
      if (!this.shouldDisplay()) {
        return;
      }
      this.field.children.forEach((child) => {
        if (child[this.field.keyName]) {
          formData.append(
            `${child.attribute}[${this.field.keyName}]`,
            child[this.field.keyName]
          );
        }
        child.fields.forEach((field) => {
          field.fill(formData);
        });
      });

      const regex = /(.*?(?:\[.*?\])+)(\[.*?)\]((?!\[).+)$/;

      for (const [key, value] of formData.entries()) {
        if (key.match(regex)) {
          formData.append(key.replace(regex, "$1$2$3]"), value);
          formData.delete(key);
        }
      }
    },

    /**
     * Update the field's internal value.
     */
    handleChange(value) {
      this.value = value;
    },

    /**
     * Whether the current form should be displayed.
     */
    shouldDisplay() {
      if (!this.field.displayIf) {
        return true;
      }

      let shouldDisplay = [];

      for (let i in this.field.displayIf) {
        const {
          attribute,
          is,
          isNot,
          isNull,
          isNotNull,
          isMoreThan,
          isLessThan,
          isMoreThanOrEqual,
          isLessThanOrEqual,
          includes,
          booleanGroup,
        } = this.field.displayIf[i];

        if (attribute) {
          const values = Object.keys(this.activeConditions)
            .filter((key) => key.match(`^${attribute}$`))
            .map((key) => this.activeConditions[key]);

          if (typeof is !== "undefined") {
            shouldDisplay.push(values.every((v) => v === is));
          } else if (typeof isNot !== "undefined") {
            shouldDisplay.push(values.every((v) => v !== isNot));
          } else if (isNotNull) {
            shouldDisplay.push(values.every((v) => Boolean(v)));
          } else if (isNull) {
            shouldDisplay.push(values.every((v) => !Boolean(v)));
          } else if (typeof isMoreThan !== "undefined") {
            shouldDisplay.push(values.every((v) => v > isMoreThan));
          } else if (typeof isLessThan !== "undefined") {
            shouldDisplay.push(values.every((v) => v < isLessThan));
          } else if (typeof isMoreThanOrEqual !== "undefined") {
            shouldDisplay.push(values.every((v) => v >= isMoreThanOrEqual));
          } else if (typeof isLessThanOrEqual !== "undefined") {
            shouldDisplay.push(values.every((v) => v <= isLessThanOrEqual));
          } else if (includes) {
            shouldDisplay.push(values.every((v) => v && includes.includes(v)));
          } else if (typeof booleanGroup !== "undefined") {
            shouldDisplay.push(
              values.every((o) => {
                let oo = JSON.parse(JSON.stringify(o)).filter((x) => {
                  return x.name === booleanGroup;
                });
                return oo && oo[0] && oo[0].checked;
              })
            );
          }
        }
      }

      return shouldDisplay.every((should) => should);
    },

    /**
     * Set up watchers for displayIf conditions using Nova's event bus.
     */
    setAllAttributeWatchers() {
      if (!this.field.displayIf) {
        return;
      }

      Nova.$on("field-value-changed", ({ attribute, value }) => {
        this.field.displayIf
          .filter((field) => attribute.match(`^${field.attribute}$`))
          .forEach(() => {
            this.localConditions[attribute] = value;
          });
      });
    },

    /**
     * Get component name.
     */
    getComponentName(child) {
      return child.prefixComponent
        ? `form-${child.component}`
        : child.component;
    },

    setConditions() {
      if (this.field.displayIf) {
        this.setAllAttributeWatchers();
      }
    },

    /**
     * Handle scrolling to the card containing validation errors.
     */
    handleErrorScrolling() {
      const cardIndex = this.findCardIndexWithError();

      if (cardIndex !== -1 && this.field.children && this.field.children[cardIndex]) {
        const wasAlreadyOpen = this.field.children[cardIndex].opened;
        this.field.children[cardIndex].opened = true;

        // Wait longer if card was closed to allow for animation
        const waitTime = wasAlreadyOpen ? 100 : 350;

        this.$nextTick(() => {
          setTimeout(() => {
            const cardRef = this.$refs[`card-${cardIndex}`];
            const cardElement = Array.isArray(cardRef) ? cardRef[0] : cardRef;

            let targetElement = null;
            if (cardElement && cardElement.$el) {
              targetElement = cardElement.$el;
            } else if (cardElement) {
              targetElement = cardElement;
            }

            if (targetElement) {
              const errorField = targetElement.querySelector('.form-control-bordered-error') ||
                                 targetElement.querySelector('.help-text-error');

              const scrollTarget = errorField ? errorField.closest('.space-y-1, .space-y-2') || errorField : targetElement;

              const rect = scrollTarget.getBoundingClientRect();
              const absoluteTop = rect.top + window.pageYOffset;

              const offset = 150;
              window.scrollTo({
                top: absoluteTop - offset,
                behavior: 'smooth'
              });
            }
          }, waitTime);
        });
      }
    },

    /**
     * Find the index of the card that contains a field with an error
     */
    findCardIndexWithError() {
      if (!this.errors || !this.errors.errors || !this.field.children) {
        return -1;
      }
      const errorKeys = Object.keys(this.errors.errors);

      for (let i = 0; i < this.field.children.length; i++) {
        const hasError = errorKeys.some(key => {
          const matchesBracket = key.startsWith(`${this.field.attribute}[${i}]`);
          const matchesDot = key.startsWith(`${this.field.attribute}.${i}.`);
          return matchesBracket || matchesDot;
        });
        if (hasError) {
          return i;
        }
      }
      return -1;
    },

    /**
     * Update validation keys to match Laravel's error format.
     */
    updateValidationKeys() {
      if (this.field.children) {
        this.field.children.forEach((child, childIndex) => {
          child.fields.forEach((field) => {
            // Store the original attribute on first access
            if (!field.hasOwnProperty('_originalAttribute')) {
              // Extract the base attribute name (remove any nested form prefix)
              const attrMatch = field.attribute.match(/\[\d+\]\[([^\]]+)\]$/);
              field._originalAttribute = attrMatch ? attrMatch[1] : field.attribute;
            }

            const fullKey = `${this.field.attribute}[${childIndex}][${field._originalAttribute}]`;

            // Set validation key - this is what Nova's HandlesValidationErrors uses
            field.validationKey = fullKey;

            // Also set the attribute to the full key to ensure it matches error keys
            // Store the original to preserve it
            if (!field._storedAttribute) {
              field._storedAttribute = field.attribute;
            }
            field.attribute = fullKey;
          });
        });
      }
    },
  },

  watch: {
    "field.children"() {
      this.setConditions();
      this.updateValidationKeys();
    },
    errors: {
      handler(newErrors) {
        if (newErrors && Object.keys(newErrors.errors).length > 0) {
          // Force update validation keys when errors are received
          this.updateValidationKeys();

          this.$nextTick(() => {
            this.handleErrorScrolling();
          });
        }
      },
      deep: true,
      immediate: true,
    },
  },

  mounted() {
    if (this.field.displayIf) {
      this.setConditions();
    }

    // Update validation keys to match Laravel's error format
    this.updateValidationKeys();
  },

  beforeUnmount() {
    if (this.field.displayIf) {
      Nova.$off("field-value-changed");
    }
  },
};
</script>
