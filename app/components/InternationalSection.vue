<template>
  <section class="international section">
    <!-- Background blur -->
    <div class="international__blur"></div>

    <!-- Decorative large "C" -->
    <div class="international__deco-c">С</div>

    <!-- Content -->
    <div class="international__content">
      <div class="international__text-block">
        <h2 class="international__title">
          Spend your money<br />everywhere.<sup class="international__asterisk">*</sup>
        </h2>
        <p class="international__desc">Forget currency exchange. One card for all your international purchases.</p>
        <button class="btn btn--white">Apply for a card</button>
      </div>

      <!-- Currency symbols -->
      <div class="international__currencies">
        <span class="international__currency">₽</span>
        <span class="international__currency">¥</span>
        <span class="international__currency">£</span>
        <span class="international__currency">€</span>
      </div>
    </div>

    <!-- Phone image -->
    <div class="international__phone"></div>

    <!-- Blur circles -->
    <div class="international__blur-circle international__blur-circle--1"></div>
    <div class="international__blur-circle international__blur-circle--2"></div>

    <!-- Footer info -->
    <div class="international__footer">
      <p class="international__footer-text">
        *We provide our services in key regions worldwide, including:<br />
        — Europe:&nbsp;United Kingdom, Germany, France, Switzerland, Italy, Russian Federation, Spain, and the EU.<br />
        — Asia-Pacific:&nbsp;China, Singapore, India, Japan, South Korea, and Vietnam.<br />
        — Middle East:&nbsp;UAE, Saudi Arabia, Qatar.<br />
        — Americas:&nbsp;USA, Canada, Brazil.
      </p>
      <a href="#" class="international__contact">Contact us for specific country availability.</a>
    </div>

    <!-- SVG decoration -->
    <div class="international__svg-deco"></div>
  </section>
</template>

<style lang="scss" scoped>
.international {
  background: $gradient-international;
  position: relative;
  overflow: hidden;

  &__blur {
    position: absolute;
    width: 563px;
    height: 622px;
    border-radius: 50%;
    background: #7EBCC5;
    filter: blur(233.65px);
    top: 181px;
    left: 172px;
    pointer-events: none;
  }

  &__deco-c {
    position: absolute;
    font-weight: $fw-bold;
    font-size: 1689.56px;
    line-height: 0.8;
    background: conic-gradient(
      from 57deg at 75% 31%,
      rgba(17,138,178,0.2) 24%,
      rgba(255,255,255,0.2) 43%,
      rgba(97,161,178,0.2) 53%
    );
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    top: -151.35px;
    left: -138.98px;
    pointer-events: none;
    user-select: none;
  }

  &__content {
    position: relative;
    z-index: 10;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 70px 120px 0;
  }

  &__text-block {
    display: flex;
    flex-direction: column;
    gap: 60px;
    max-width: 650px;
  }

  &__title {
    font-size: $fs-72;
    font-weight: $fw-semibold;
    line-height: 1;
    color: $color-white;
  }

  &__asterisk {
    font-size: 36px;
    font-weight: $fw-light;
  }

  &__desc {
    font-size: $fs-36;
    font-weight: $fw-medium;
    line-height: 1;
    color: $color-white;
  }

  &__currencies {
    display: flex;
    align-items: center;
    gap: 0;
    position: absolute;
    top: 396px;
    left: 120px;
  }

  &__currency {
    font-size: 353.65px;
    font-weight: $fw-bold;
    line-height: 0.8;
    background: linear-gradient(192deg, rgba(255,255,255,0.4) 23%, rgba(120,170,183,0.4) 94%);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;

    &:nth-child(2) {
      background: linear-gradient(213deg, rgba(255,255,255,0.4) 50%, rgba(96,164,181,0.4) 87%);
      -webkit-background-clip: text;
      background-clip: text;
    }

    &:nth-child(3) {
      background: linear-gradient(151deg, rgba(255,255,255,0.4) 35%, rgba(73,173,176,0.4) 94%);
      -webkit-background-clip: text;
      background-clip: text;
    }

    &:nth-child(4) {
      background: linear-gradient(92deg, rgba(255,255,255,0.4) 22%, rgba(58,208,164,0.4) 66%);
      -webkit-background-clip: text;
      background-clip: text;
    }
  }

  &__phone {
    position: absolute;
    top: 270px;
    right: 0;
    width: 626.31px;
    height: 934.06px;
    background: url('/images/phone.svg') center / cover no-repeat;
    box-shadow: 0 4.24px 69.91px rgba(255,255,255,0.25);
    z-index: 5;
  }

  &__blur-circle {
    position: absolute;
    width: 407.58px;
    height: 400px;
    border-radius: 50%;
    pointer-events: none;
    filter: blur(210.7px);

    &--1 {
      background: #449AA7;
      bottom: -100px;
      right: 300px;
    }

    &--2 {
      background: #118AB2;
      top: 283px;
      right: 50px;
    }
  }

  &__footer {
    position: absolute;
    bottom: 172px;
    left: 120px;
    z-index: 10;
    display: flex;
    flex-direction: column;
    gap: 28px;
    max-width: 587px;
  }

  &__footer-text {
    font-size: $fs-12;
    font-weight: $fw-regular;
    line-height: 1.2;
    color: $color-white;
  }

  &__contact {
    font-size: $fs-12;
    font-weight: $fw-regular;
    line-height: 1;
    color: #2271D0;
    text-decoration: underline;

    &:hover {
      opacity: 0.8;
    }
  }

  &__svg-deco {
    position: absolute;
    top: 182px;
    left: 368px;
    width: 1157.23px;
    height: 1130.92px;
    background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg'%3E%3C/svg%3E") center / contain no-repeat;
    opacity: 0.5;
    pointer-events: none;
  }
}
</style>
