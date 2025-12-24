<template>
    <div class="section-wrapper-container">
        <div class="main-scroll-container-horizontal" ref="section2">
            <div class="scroll-horizontal-container">
                <div class="scroll-fill-horizontal" :style="{ width: scrollPercent + '%' }"></div>
            </div>

            <div class="sticky-wrapper">
                <div class="horizontal-center">
                    <span class="OvervieTab-horizontal">{{ activeIndex + 1 }} / 3</span>
                </div>

                <div class="main-visual-frame" ref="zoomFrame">
                    <div class="text-slide-wrapper">
                        <transition name="slide-up" mode="out-in">
                            <h1 :key="activeIndex" class="horizontal-text">
                                {{ menuItemsHorizontal[activeIndex] }}
                            </h1>
                        </transition>
                    </div>

                    <div class="image-container" ref="imgContainer">
                        <transition name="fade-bg">
                            <div :key="activeIndex" class="image-bg-full"
                                :style="{ backgroundImage: `url(${images[activeIndex]})` }"></div>
                        </transition>
                    </div>

                    <button class="horizontal-learnMore">Learn More</button>
                </div>
            </div>
        </div>

        <div class="footerThankYou">
            <h1 class="thankyou-title">Thank You</h1>
        </div>
    </div>
</template>

<script>
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

export default {
    name: 'AppSection2',
    data() {
        return {
            activeIndex: 0,
            scrollPercent: 0,
            menuItemsHorizontal: ['plan', 'design', 'build'],
            images: [
                require('../assets/images/638e3f15b3ed3463ebe6038b_pexels-wendy-wei-14397945.jpg'),
                require('../assets/images/638e4092e9575c0f9629ae01_walls.jpg'),
                require('../assets/images/638e45c467fd8f44a5687f97_pexels-cottonbro-studio-5474032.jpg')
            ]
        }
    },
    mounted() {
        const section = this.$refs.section2;
        const imgContainer = this.$refs.imgContainer;

        ScrollTrigger.create({
            trigger: section,
            start: "top top",
            end: "+=500%",
            pin: true,
            scrub: 0.5,
            onUpdate: (self) => {
                this.scrollPercent = self.progress * 100;

                const progress = self.progress;
                if (progress < 0.33) {
                    this.activeIndex = 0;
                } else if (progress < 0.66) {
                    this.activeIndex = 1;
                } else {
                    this.activeIndex = 2;
                }
            }
        });

        gsap.fromTo(imgContainer,
            { scale: 0, opacity: 0, borderRadius: "0%" },
            {
                scale: 1,
                opacity: 1,
                borderRadius: "0%",
                ease: "power2.inOut",
                scrollTrigger: {
                    trigger: section,
                    start: "top top",
                    end: "+=150%",
                    scrub: 1
                }
            }
        );
    }
}
</script>