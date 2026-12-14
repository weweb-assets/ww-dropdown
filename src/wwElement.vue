<template>
  <div>
    <div
      ref="triggerElement"
      @click="handleClick"
      @mouseenter="handleHoverIn"
      @mouseleave="handleHoverOut"
      @contextmenu.prevent="handleRightClick"
      :data-trigger-uid="id"
    >
      <wwLayout class="layout content-layout" path="triggerLayout" />
    </div>
    <teleport :to="appDiv" v-if="!delayedIsClosed">
      <div
        :style="style"
        class="dropdown"
        ww-responsive="dropdown"
        ref="dropdownElement"
        :data-dropdown-uid="id"
      >
        <div @mouseenter="handleHoverIn" @mouseleave="handleHoverOut">
          <Transition :name="content.animated ? 'slide' : ''">
            <wwLayout v-if="delayedIsOpen" path="dropdownLayout" />
          </Transition>
        </div>
      </div>
    </teleport>
  </div>
</template>

<script>
import {
  ref,
  useTemplateRef,
  onUnmounted,
  computed,
  watch,
  nextTick,
  onMounted,
  inject,
  provide,
} from "vue";
export default {
  props: {
    content: { type: Object, required: true },
    wwFrontState: { type: Object, required: true },
    /* wwEditor:start */
    wwEditorState: { type: Object, required: true },
    /* wwEditor:end */
  },
  emits: ["update:sidepanel-content"],
  data() {
    return {
      dropdownSize: 0,
    };
  },
  setup(props, { emit }) {
    const appDiv = wwLib.getFrontDocument().querySelector("#app");
    const isEditing = computed(() => {
      /* wwEditor:start */
      return props.wwEditorState.isEditing;
      /* wwEditor:end */
      // eslint-disable-next-line no-unreachable
      return false;
    });
    const forceOpenInEditor = computed(() => {
      /* wwEditor:start */
      return props.wwEditorState.sidepanelContent.forceOpenInEditor;
      /* wwEditor:end */
      return false;
    });
    const triggerElementRef = useTemplateRef("triggerElement");
    const dropdownElementRef = useTemplateRef("dropdownElement");

    const id = wwLib.wwUtils.getUid();
    const registerAsChild = inject("__ww-dropdown_registerAsChild", () => {});
    const unregisterAsChild = inject(
      "__ww-dropdown_unregisterAsChild",
      () => {}
    );
    const ids = [id];
    provide("__ww-dropdown_registerAsChild", (childId) => {
      if (!ids.includes(childId)) {
        ids.push(childId);
      }
      registerAsChild(childId);
    });
    provide("__ww-dropdown_unregisterAsChild", (childId) => {
      const index = ids.indexOf(childId);
      if (index !== -1) {
        ids.splice(index, 1);
      }
      unregisterAsChild(childId);
    });
    onMounted(() => {
      registerAsChild(id);
    });
    onUnmounted(() => {
      unregisterAsChild(id);
    });

    const triggerBox = ref({});
    const dropdownHeight = ref(0);
    let dropdownResizeObserver = null;
    watch(dropdownElementRef, (element, previousElement) => {
      if (previousElement) dropdownResizeObserver?.unobserve(previousElement);
      if (!element) return;
      dropdownResizeObserver ??= new ResizeObserver(([entry]) => {
        dropdownHeight.value = entry.contentRect.height;
      });
      dropdownResizeObserver.observe(element);
    });
    const synchronizeTriggerBox = () => {
      if (!triggerElementRef?.value) return;
      const box = triggerElementRef.value.getBoundingClientRect();
      triggerBox.value = {
        left: box.left,
        right: box.right,
        top: box.top,
        bottom: box.bottom,
        width: box.width,
        height: box.height,
      };
    };

    function onWindowClick(event) {
      if (props.content.disabled) return;
      if (
        props.content.triggerType === "hover" &&
        props.wwFrontState.screenSize === "default"
      )
        return;
      const triggerParent = event.target.closest("[data-trigger-uid]");
      if (triggerParent) {
        const triggerUid = triggerParent.getAttribute("data-trigger-uid");
        if (ids.includes(triggerUid)) return;
      }
      const dropdownParent = event.target.closest("[data-dropdown-uid]");
      if (dropdownParent) {
        const dropdownUid = dropdownParent.getAttribute("data-dropdown-uid");
        if (ids.includes(dropdownUid)) return;
      }
      isOpened.value = false;
    }

    const isOpened = ref(false);
    const isDisplayed = computed(() => {
      if (props.content.disabled) return false;
      return (
        isOpened.value || (isEditing.value && Boolean(forceOpenInEditor.value))
      );
    });
    const delayedIsOpen = ref(isDisplayed.value);
    const delayedIsClosed = ref(!isDisplayed.value);
    const timeoutId = ref(null);
    let unmountTimeoutId = null;

    /* wwEditor:start */
    watch(isEditing, () => {
      clearTimeout(timeoutId.value);
      isOpened.value = false;
    });
    const elementUid = inject("_wwElementUid", null);
    const componentId = inject("_wwElementComponentId", null);
    const isSelectedInEditor = computed(() => {
      if (!props.wwEditorState.canBeEdited || !props.wwEditorState.isSingleSelected) return false;
      if (props.wwEditorState.isExactlySelected) return true;
      const selection = wwLib.editorSelectionStore.selectedComponent.value;
      if (selection?.type !== "element" || selection.uid !== elementUid || selection.componentId) return false;
      // The Navigator selects by UID. Its button targets the first registered instance.
      const instances = wwLib.globalVariables.componentLocalInformation.get(elementUid);
      return Object.keys(instances || {})[0] === `${componentId}`;
    });
    watch(
      [isDisplayed, isSelectedInEditor],
      ([displayed, isSelected]) => {
        if (!isSelected) return;
        if (props.wwEditorState.sidepanelContent.isOpenInEditor === displayed) return;
        emit("update:sidepanel-content", {
          path: "isOpenInEditor",
          value: displayed,
        });
      },
      { immediate: true }
    );
    /* wwEditor:end */

    let resizeObserver = null;
    let scrollableParents = [];

    function setScrollableParents(element) {
      scrollableParents = [];
      let p = element.parentNode;
      while (p && p !== wwLib.getFrontDocument().body) {
        const s = wwLib.getFrontWindow().getComputedStyle(p);
        if (
          /(auto|scroll|overlay)/.test(s.overflow + s.overflowY + s.overflowX)
        )
          scrollableParents.push(p);
        p = p.parentNode;
      }
      scrollableParents.push(wwLib.getFrontWindow());
    }

    function startPositioningDropdown() {
      synchronizeTriggerBox();
      wwLib.getFrontDocument().addEventListener("click", onWindowClick);
      resizeObserver = new ResizeObserver((entries) => {
        const entry = entries[0];
        triggerBox.value.width = entry.contentRect.width;
        triggerBox.value.height = entry.contentRect.height;
      });
      resizeObserver.observe(triggerElementRef.value);
      setScrollableParents(triggerElementRef.value);
      scrollableParents.forEach((p) => {
        p.addEventListener("scroll", synchronizeTriggerBox, { passive: true });
        wwLib
          .getFrontWindow()
          .addEventListener("resize", synchronizeTriggerBox);
      });
    }

    function stopPositioningDropdown() {
      wwLib.getFrontDocument().removeEventListener("click", onWindowClick);
      resizeObserver?.disconnect();
      scrollableParents.forEach((p) => {
        p.removeEventListener("scroll", synchronizeTriggerBox);
        wwLib
          .getFrontWindow()
          .removeEventListener("resize", synchronizeTriggerBox);
      });
      scrollableParents = [];
    }

    watch(isDisplayed, (displayed) => {
      if (displayed) {
        clearTimeout(unmountTimeoutId);
        startPositioningDropdown();
        delayedIsClosed.value = false;
        nextTick(() => {
          delayedIsOpen.value = true;
        });
      } else {
        stopPositioningDropdown();
        delayedIsOpen.value = false;
        nextTick(() => {
          unmountTimeoutId = setTimeout(() => {
            if (!isDisplayed.value) delayedIsClosed.value = true;
          }, 250);
        });
      }
    });

    onMounted(() => {
      if (isDisplayed.value) {
        startPositioningDropdown();
      }
    });

    onUnmounted(() => {
      stopPositioningDropdown();
      dropdownResizeObserver?.disconnect();
      clearTimeout(timeoutId.value);
      clearTimeout(unmountTimeoutId);
    });

    watch(
      () => props.content?.disabled,
      (disabled) => {
        if (!disabled) return;
        isOpened.value = false;
        clearTimeout(timeoutId.value);
        /* wwEditor:start */
        if (forceOpenInEditor.value) {
          emit("update:sidepanel-content", {
            path: "forceOpenInEditor",
            value: false,
          });
        }
        /* wwEditor:end */
      }
    );

    watch(
      () => props.content.triggerType,
      (newValue, oldValue) => {
        if (newValue === oldValue) return;
        isOpened.value = false;
        clearTimeout(timeoutId.value);
      }
    );

    return {
      appDiv,
      synchronizeTriggerBox,
      triggerBox,
      dropdownHeight,
      isOpened,
      timeoutId,
      isEditing,
      isDisplayed,
      delayedIsClosed,
      delayedIsOpen,
      id,
    };
  },
  computed: {
    resolvedPosition() {
      const position = this.content.position;
      if (
        !this.content.autoVertical ||
        (position !== "top" && position !== "bottom")
      )
        return position;
      const spaceAbove = this.triggerBox.top;
      const spaceBelow =
        wwLib.getFrontWindow().innerHeight - this.triggerBox.bottom;
      const [preferredSpace, oppositeSpace] =
        position === "bottom"
          ? [spaceBelow, spaceAbove]
          : [spaceAbove, spaceBelow];
      return this.dropdownHeight > preferredSpace &&
        oppositeSpace > preferredSpace
        ? this.getOppositeSide(position)
        : position;
    },
    style() {
      const style = {};
      const position = this.resolvedPosition;
      const alignment = this.content.alignment;

      const offsetX =
        this.content.offsetX !== undefined ? this.content.offsetX : "0px";
      const offsetY =
        this.content.offsetY !== undefined ? this.content.offsetY : "0px";

      switch (position) {
        case "top":
          style[
            "bottom"
          ] = `calc(100% - ${this.triggerBox.bottom}px + ${this.triggerBox.height}px + ${offsetY})`;
          break;
        case "bottom":
          style[
            "top"
          ] = `calc(${this.triggerBox.top}px + ${this.triggerBox.height}px + ${offsetY})`;
          break;
        case "left":
          style[
            "right"
          ] = `calc(100% - ${this.triggerBox.right}px + ${this.triggerBox.width}px + ${offsetX})`;
          break;
        case "right":
          style[
            "left"
          ] = `calc(${this.triggerBox.left}px + ${this.triggerBox.width}px + ${offsetX})`;
          break;
      }

      if (this.content.animated) {
        switch (position) {
          case "top":
            style["--slideOriginY"] = offsetY;
            break;
          case "bottom":
            style["--slideOriginY"] = `calc(-1 * ${offsetY})`;
            style["--slideOriginX"] = "0px";
            break;
          case "left":
            style["--slideOriginX"] = offsetX;
            style["--slideOriginY"] = "0px";
            break;
          case "right":
            style["--slideOriginX"] = `calc(-1 * ${offsetX})`;
            style["--slideOriginY"] = "0px";
            break;
        }
      }

      switch (alignment) {
        case "start":
          if (position === "top" || position === "bottom") {
            if (this.content.animated) {
              style["--transformOrigin"] =
                this.getOppositeSide(position) + " left";
            }
            style["left"] = `calc(${offsetX} + ${this.triggerBox.left}px)`;
            style["--slideOriginX"] = "-" + offsetX;
          } else {
            if (this.content.animated) {
              style["--transformOrigin"] =
                "top " + this.getOppositeSide(position);
            }
            style["top"] = `calc(${this.triggerBox.top}px + ${offsetY})`;
          }
          break;
        case "center":
          if (position === "top" || position === "bottom") {
            if (this.content.animated) {
              style["--transformOrigin"] =
                this.getOppositeSide(position) + " center";
            }
            style["left"] = `calc(${offsetX} + ${this.triggerBox.left}px)`;
            style[
              "transform"
            ] = `translateX( calc(-50% + (${this.triggerBox.width}px / 2) + ${offsetX}))`;
            style["--slideOriginX"] = `0px`;
          } else {
            if (this.content.animated) {
              style["--transformOrigin"] =
                "center " + this.getOppositeSide(position);
            }
            style["top"] = `calc(${this.triggerBox.top}px + ${offsetY})`;
            style[
              "transform"
            ] = `translateY(calc(-50% + (${this.triggerBox.height}px / 2) + ${offsetY}))`;
            style[
              "--slideOriginY"
            ] = `calc(-0.5 * ((${this.triggerBox.width}px / 2) + ${offsetX}))`;
          }
          break;
        case "end":
          if (position === "top" || position === "bottom") {
            if (this.content.animated) {
              style["--transformOrigin"] = "center";
            }
            style[
              "right"
            ] = `calc(100% - ${this.triggerBox.right}px + ${offsetX})`;
            style["--slideOriginX"] = offsetX;
          } else {
            if (this.content.animated) {
              style["--transformOrigin"] =
                "bottom " + this.getOppositeSide(position);
            }
            style[
              "bottom"
            ] = `calc(100% - ${this.triggerBox.bottom}px + ${offsetY})`;
          }
          break;
      }

      style["z-index"] = this.content.dropdownZIndex || "unset";

      return style;
    },
  },
  methods: {
    /* wwEditor:start */
    toggleForceOpenInEditor() {
      if (!this.isEditing) return;
      if (this.content.disabled) {
        wwLib.wwNotification.open({
          text: "The dropdown can't be opened in the editor because it's disabled.",
          duration: 3000,
        });
        return;
      }
      const shouldOpen = !this.isDisplayed;
      if (!shouldOpen) this.closeDropdown();
      this.$emit("update:sidepanel-content", {
        path: "forceOpenInEditor",
        value: shouldOpen,
      });
    },
    /* wwEditor:end */
    handleClick() {
      if (
        this.content.triggerType === "click" ||
        (this.wwFrontState.screenSize !== "default" && !this.isEditing)
      ) {
        if (!this.content.disabled) this.isOpened = !this.isOpened;
      }
    },
    closeDropdown() {
      this.isOpened = false;
    },
    handleHoverIn() {
      if (
        this.content.triggerType === "hover" &&
        this.wwFrontState.screenSize === "default" &&
        !this.isEditing
      ) {
        clearTimeout(this.timeoutId);
        if (!this.content.disabled) this.isOpened = true;
      }
    },
    handleHoverOut() {
      if (this.content.triggerType === "hover") {
        this.timeoutId = setTimeout(() => {
          if (!this.content.disabled) this.isOpened = false;
        }, 200);
      }
    },
    handleRightClick() {
      if (
        this.content.triggerType === "right-click" ||
        (this.wwFrontState.screenSize !== "default" && !this.isEditing)
      ) {
        if (!this.content.disabled) this.isOpened = !this.isOpened;
      }
    },
    getOppositeSide(side) {
      const transformations = {
        top: "bottom",
        bottom: "top",
        left: "right",
        right: "left",
      };

      return transformations[side];
    },
  },
};
</script>

<style lang="scss" scoped>
:root {
  --slideOriginX: 0px;
  --slideOriginY: 0px;
  --transformOrigin: top left;
}

.dropdown {
  position: fixed;
}

.slide-enter-active,
.slide-leave-active {
  transition: all 0.2s ease;
  transform-origin: var(--transformOrigin);
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
  transform: translate(var(--slideOriginX), var(--slideOriginY)) scale(0.1);
}
</style>
