<template>
  <div class="slider-component">
    <div class ="item-name">{{slider.metadata.name}}:</div>
    <VField :name="slider.metadata.name" v-model="vModel"
            :rules="between" v-slot="{errors}">
      <div v-if="slider.value.length > 1" :class="slider.metadata.vertical? 'mt-3' : 'mt-5'">
          <vue-slider v-model="vModel"
                      :min="slider.min"
                      :max="slider.max"
                      :interval="slider.step"
                      :direction="sliderDirection(slider)"
                      :style="[slider.metadata.vertical? {'height': '300px'} : {}]"
                      tooltip="always"
                      :tooltipPlacement="slider.metadata.vertical? 'right' : 'top'" :order="false">
          </vue-slider>
      </div>
      <div v-else :class="slider.metadata.vertical? 'mt-3' : 'mt-5'">
          <vue-slider v-model="vModel"
                      :min="slider.min"
                      :max="slider.max"
                      :interval="slider.step"
                      :direction="sliderDirection(slider)"
                      :style="[slider.metadata.vertical ? {'height': '300px'} : {}]"
                      tooltip="always"
                      :tooltipPlacement="slider.metadata.vertical? 'right' : 'top'">
          </vue-slider>
      </div>
      <span class="error">{{ errors[0] }}</span>
    </VField>
  </div>
</template>

<script>
import VueSlider from 'vue-slider-component';
import 'vue-slider-component/theme/default.css';
import { Field as VField } from 'vee-validate';
// import { isArray } from 'vue';

export default {
  components: {
    VField,
    VueSlider,
  },
  name: 'SliderElement',
  props: {
    item: Object,
    parent_index: Number,
  },
  computed: {
    vModel: {
      get() {
        return this.item.value;
      },
      set(val) {
        this.item.value = val;
        return this.vModel;
      },
    },
  },
  data() {
    return {
      slider: this.item,
    };
  },
  methods: {

    between(value) {
      console.log(value);
      if (!Array.isArray(value)) {
        return value >= this.item.min && value <= this.item.max;
      }
      return value.every((num) => num >= this.item.min && num <= this.item.max);
    },
    /** parse slider direction for the usage in the vue-slider
     * @param {Object} sliderItem
     * @returns 'ttb'|'ltr'
     */
    sliderDirection(sliderItem) {
      if (sliderItem.metadata.vertical) {
        return 'ttb';
      }
      return 'ltr';
    },
  },
};
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>

</style>
