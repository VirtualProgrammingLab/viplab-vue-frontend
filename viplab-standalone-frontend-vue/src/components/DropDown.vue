<template>
  <div class="dropdown-component">
    <div class="item-name">{{ dropitem.metadata.name }}:</div>
    <VField v-model="vModel"
            type="select"
            :name="dropitem.metadata.name"
            :multiple="dropitem.multiple"
            :rules="`${oneof ? 'dropdownOneOf|dropdownRequired' : (minone ? 'dropdownMinOne|dropdownRequired' : '')}`"
            v-slot="{ errors, field, value }">
      <div class="dropdown form-group">
        <select class="form-control"
          :id="dropitem.identifier"
          :name="dropitem.metadata.name"
          v-bind="field"
          v-model="field.value"
          :multiple="dropitem.multiple"
        >
          <option
            v-for="(disabled, index) in itemsDisabled(dropitem)"
            disabled
            :key="'dropdis' + ' ' + index"
            :label="disabled.text || disabled.value"
            :value="disabled.value"

          >
            {{ disabled.value }}
          </option>
          <option
            v-for="(drop, index) in itemWithoutDisabled(dropitem)"
            :key="'drop' + ' ' + index"
            :label="drop.text || drop.value"
            :value="drop.value"
            :selected="Array.isArray(value) ? value.includes(drop.value) : value === drop.value"
          >
            {{ drop.value }}
          </option>
        </select>
      </div>
      <span class="error">{{ errors[0] }}</span>
    </VField>
  </div>
</template>

<script>
import { Field, defineRule } from 'vee-validate';
import { required } from '@vee-validate/rules';

defineRule(
  'dropdownRequired',
  // an explicitly provided empty string is a valid value for a dropdown
  (value) => (value === '' || (Array.isArray(value) && value.includes('')) || required(value)
    ? true
    : 'This field is required'),
  //(value) => { console.log("dropdown required " + value); return true; }
);

defineRule('dropdownOneOf', (value) => {
  console.log("dropdown oneof " + value);
  if (!Array.isArray(value)) {
    return true;
  }
  return 'Only choose one!';
});

defineRule('dropdownMinOne', (value) => {
  // console.log("dropdown minone  " + value);
  // "" counts as a selected value, arrays need at least one entry
  if (value === '' || (Array.isArray(value) && value.length >= 1)) {
    return true;
  }
  return 'Choose one or more!';
});

export default {
  name: 'DropDown',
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
        // return this.vModel;
      },
    },
    oneof() {
      return this.dropitem.validation === 'oneof';
    },
    minone() {
      return this.dropitem.validation === 'minone';
    },
  },
  data() {
    return {
      dropitem: this.item,
    };
  },
  methods: {
    /** get all values of an item that are not disabled */
    itemWithoutDisabled(item) {
      const array = [];
      for (let i = 0; i < item.options.length; i += 1) {
        if (!item.options[i].disabled) {
          array.push(item.options[i]);
        }
      }
      return array;
    },
    itemsDisabled(item) {
      const array = [];
      for (let i = 0; i < item.options.length; i += 1) {
        if (item.options[i].disabled) {
          array.push(item.options[i]);
        }
      }
      return array;
    },
  },
};
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
  select {
    overflow: auto;
  }
  .error{
    color: red;
  }

</style>
