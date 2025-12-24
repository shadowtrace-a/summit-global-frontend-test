<template>
    <div class="ContainerHeaderVue desktop-only">
        <div class="scroll-indicator-container">
            <div class="scroll-fill" :style="{ height: scrollPercentGlobal + '%' }"></div>
        </div>
        <div class="containerHeader">
            <div class="NavbarLeft">
                <div class="OvervieNavbar-left">
                    <div v-for="(label, i) in menuItems" :key="i" class="OvervieTab-navbar"
                        :class="{ active: currentStep == i + 1 }">
                        <p class="OvervieTab-text">{{ label }}</p>
                        <div class="menu-line-container">
                            <div class="menu-line-fill"
                                :style="{ width: currentStep == i + 1 ? scrollPercentStep + '%' : '0%' }"></div>
                        </div>
                    </div>
                </div>
            </div>
            <div class="NavbarRightUI">
                <p class="slideNumber-Fixed">{{ currentStep }} / 3</p>
            </div>
        </div>
    </div>
</template>

<script>
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

export default {
    name: 'AppHeader',
    data() {
        return {
            currentStep: 1,
            scrollPercentGlobal: 0,
            scrollPercentStep: 0,
            menuItems: ['plan', 'design', 'build']
        }
    },
    mounted() {
        window.addEventListener('update-step', (e) => {
            this.currentStep = e.detail;
        });

        window.addEventListener('scroll', () => {
            const winScroll = window.scrollY;
            const docHeight = document.documentElement.scrollHeight - window.innerHeight;
            if (docHeight <= 0) return;
            this.scrollPercentGlobal = (winScroll / docHeight) * 100;
            const totalSections = 3;
            const sectionHeight = docHeight / totalSections;
            let progress = ((winScroll % sectionHeight) / sectionHeight) * 100;
            this.scrollPercentStep = Math.min(Math.max(progress, 0), 100);
            window.dispatchEvent(new CustomEvent('scroll-progress', { detail: this.scrollPercentStep }));
        });

        gsap.to(".ContainerHeaderVue", {
            scrollTrigger: {
                trigger: ".main-scroll-container-horizontal",
                start: "top 80%",
                end: "top 20%",
                scrub: true,
                toggleActions: "play reverse play reverse"
            },
            opacity: 0,
            pointerEvents: "none",
            y: -50
        });
    }
}
</script>