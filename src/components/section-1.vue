<template>
    <div class="main-scroll-container">
        <div class="fixed-visual-layer desktop-only">
            <div class="left-text-area">
                <transition name="fade-fast" mode="out-in">
                    <div :key="activeIndex" class="text-wrapper">
                        <h1 class="title">{{ steps[activeIndex - 1].title }}</h1>
                        <p class="pragraf">{{ steps[activeIndex - 1].desc }}</p>
                    </div>
                </transition>
            </div>

            <div class="right-image-area">
                <div class="image-frame" :class="'bg-' + activeIndex">
                    <div class="center-icon-container">
                        <transition name="zoom-fade" mode="out-in">
                            <div class="icon-box" :key="activeIndex">
                                <span v-if="activeIndex == 1">🌐</span>
                                <span v-if="activeIndex == 2">📐</span>
                                <span v-if="activeIndex == 3">🏗️</span>
                            </div>
                        </transition>
                    </div>
                </div>
            </div>
        </div>

        <div class="scroll-triggers">
            <div v-for="(step, n) in steps" :key="n" class="trigger-block" :data-index="n + 1">
                <div class="mobile-only-content">
                    <div class="mobile-icon-box">
                        <span v-if="n == 0">🌐</span>
                        <span v-if="n == 1">📐</span>
                        <span v-if="n == 2">🏗️</span>
                    </div>

                    <h1 class="mobile-title">{{ step.title }}</h1>
                    <p class="mobile-desc">{{ step.desc }}</p>

                    <div class="mobile-image-wrapper">
                        <div class="mobile-img" :class="'bg-' + (n + 1)"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
export default {
    name: 'AppSection1',
    data() {
        return {
            activeIndex: 1,
            steps: [
                { title: "Time to paint the room walls", desc: "Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat." },
                { title: "The sitemap of the experience", desc: "Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat." },
                { title: "Finalizing the build", desc: "Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat." }
            ]
        }
    },
    mounted() {
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const index = parseInt(entry.target.getAttribute('data-index'));
                    this.activeIndex = index;
                    window.dispatchEvent(new CustomEvent('update-step', { detail: index }));
                }
            });
        }, { threshold: 0.5 });
        document.querySelectorAll('.trigger-block').forEach(el => observer.observe(el));
    }
}
</script>