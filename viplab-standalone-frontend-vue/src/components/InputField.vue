<template>
  <div class="inputfield-component">
    <!-- if validation is set to pattern -->
    <template v-if="pattern" >
      <div v-if="input.metadata.type==='text'">
          <label class="item-name mr-2" :for="input.identifier">{{ input.metadata.name }}: </label>
          <Field type="text" class="form-control" :id="input.identifier"
                 :name="input.metadata.name" :maxlength="input.maxlength" v-model="vModel"
                 :rules="{required: true, inputFieldRegex: input.pattern}" v-slot="{field}">
            <input :id="input.identifier" v-bind="field" />
          </Field>
      </div>
      <div v-if="input.metadata.type==='number'">
          <label class="item-name mr-2" :for="input.identifier">{{ input.metadata.name }}: </label>
          <Field type="number" class="form-control" :id="input.identifier"
                 :name="input.metadata.name" :max="input.max" :min="input.min"
                 :step="input.step" v-model="vModel"
                 :rules="{required: true, inputFieldRegex: input.pattern}"></Field>
      </div>
    </template>
    <!-- if validation is set to range -->
    <template v-else-if="range">
      <div v-if="input.metadata.type==='text'">
          <label class="item-name mr-2" :for="input.identifier">{{ input.metadata.name }}: </label>
          <Field type="text" class="form-control" :id="input.identifier"
                 :name="input.metadata.name" :maxlength="input.maxlength" v-model="vModel"
                 :rules="{required: true, inputFieldRange:[input.min, input.max]}"></Field>
      </div>
      <div v-if="input.metadata.type==='number'">
          <label class="item-name mr-2" :for="input.identifier">{{ input.metadata.name }}: </label>
          <Field type="number" class="form-control" :id="input.identifier"
                 :name="input.metadata.name" :max="input.max" :min="input.min"
                 :step="input.step" v-model="vModel"
                 :rules="{required: true, inputFieldRange:[input.min, input.max]}"></Field>
      </div>
      <ErrorMessage :name="input.metadata.name"></ErrorMessage>
    </template>
    <!-- if validation is set to none -->
    <template v-else>
      <div v-if="input.metadata.type==='text'">
          <label class="item-name mr-2" :for="input.identifier">{{ input.metadata.name }}: </label>
          <Field autocomplete="off" type="text" class="form-control" :id="input.identifier"
                 :name="input.metadata.name" :maxlength="input.maxlength" v-model="vModel"></Field>
      </div>
      <div v-if="input.metadata.type==='number'">
          <label class="item-name mr-2" :for="input.identifier">{{ input.metadata.name }}: </label>
          <Field autocomplete="off" type="number" class="form-control" :id="input.identifier"
                 :name="input.metadata.name" :max="input.max" :min="input.min"
                 :step="input.step" v-model="vModel"></Field>
      </div>
    </template>
  </div>
</template>

<script>
import { Field, ErrorMessage, defineRule } from 'vee-validate';
import { required } from '@vee-validate/rules';

import base64url from 'base64url';

defineRule(
  'required',
  (value) => (required(value) ? true : 'This field is required'),
);
defineRule('inputFieldRegex', (value, arg) => {
  // console.log("inputfield oneof " + value + " arg: " + arg);
  const regex = new RegExp(arg);
  if (regex.test(value)) {
    return true;
  }
  return `Field format invalid! Has to be: ${arg}`;
});

defineRule('inputFieldRange', (value, [min, max]) => {
  // console.log("inputfield oneof " + value + " min: " + min + " max: " + max);
  if (value >= min && value <= max) {
    return true;
  }
  return `Value has to be between ${min} and ${max}!`;
});

export default {
  name: 'InputField',
  components: {
    Field,
    ErrorMessage,
  },
  props: {
    item: Object,
    parent_index: Number,
  },
  computed: {
    vModel: {
      get() {
        if (this.item.metadata.type === 'number') {
          return this.item.value;
        }
        return base64url.decode(this.item.value);
      },
      set(val) {
        if (this.item.metadata.type === 'number') {
          this.item.value = val;
        } else {
          this.item.value = base64url(val);
        }
        this.$forceUpdate();
        return this.vModel;
      },
    },
    range() {
      return this.input.validation === 'range';
    },
    pattern() {
      return this.input.validation === 'pattern';
    },
  },
  data() {
    return {
      input: this.item,
    };
  },
};
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
</style>
