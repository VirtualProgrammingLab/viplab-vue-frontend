<template>
  <div class="togglebutton-component form-item toggle">
    <div class ="item-name">{{toggl.metadata.name}}:</div>
    <VField v-for="(toggle, index) in toggl.options"
            :name="toggl.identifier"
            type="checkbox"
            :value="toggle.value"
            :key="index"
            v-model="vModel"
            :rules="`${onlyone ? 'toggleOneOf|required' : (minone ? 'toggleMinOne|required' : '')}`"
            v-slot="{field, errors, meta}">
      <div>
        <label>
          <p class="slider-label"> {{ toggle.text || toggle.value }}</p>
          <input
            :id="toggl.identifier + '-' + index"
            type="checkbox"
            v-bind="field"
            :value="toggle.value"
          >
          <span class="slider"></span>
        </label>
      </div>
      <span class="error">{{ errors[0] }}</span>
    </VField>
  </div>
</template>

<script>
import { Field, defineRule } from 'vee-validate';
import { required } from '@vee-validate/rules';

defineRule(
  'required',
  (value) => (required(value) ? true : 'This field is required'),
);

defineRule('toggleOneOf', (value) => {
  // console.log("toggle oneof " + value);
  if (value.length > 0 && value.length === 1) {
    return true;
  }
  return 'Only choose one!';
});

defineRule('toggleMinOne', (value) => {
  // console.log("toggle minone " + value);
  if (value.length >= 1) {
    return true;
  }
  return 'Choose one or more!';
});

export default {
  name: 'ToggleButton',
  components: {
    VField: Field,
  },
  props: {
    item: Object,
    parent_index: Number,
  },
  computed: {
    vModel: {
      get() {
        return this.item.selected;
      },
      set(val) {
        this.item.selected = val;
        this.$forceUpdate();
        return this.vModel;
      },
    },
    onlyone() {
      if (this.toggl.validation === 'onlyone') {
        return true;
      }
      return false;
    },
    minone() {
      if (this.toggl.validation === 'minone') {
        return true;
      }
      return true;
    },
  },
  data() {
    return {
      toggl: this.item,
    };
  },
};
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.error{
  color: red;
}

.slider-label {
  margin-bottom: 2em;
}
</style>
