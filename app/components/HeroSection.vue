<template>
  <section class="hero section">
    <!-- Decorative blurred circles -->
    <div class="hero__blur hero__blur--yellow"></div>
    <div class="hero__blur hero__blur--green"></div>
    <div class="hero__blur hero__blur--orange"></div>
    <div class="hero__blur hero__blur--blue"></div>
    <div class="hero__blur hero__blur--pink"></div>

    <!-- Large decorative "C" letters -->
    <div class="hero__deco-c hero__deco-c--1">С</div>
    <div class="hero__deco-c hero__deco-c--2">С</div>
    <div class="hero__deco-c hero__deco-c--3">С</div>
    <div class="hero__deco-c hero__deco-c--4">С</div>

    <!-- Hero photo -->
    <div class="hero__photo"></div>

    <!-- FDIC info -->
    <div class="hero__fdic">
      <img src="/images/fdic.svg" alt="FDIC" class="hero__fdic-logo" />
      <span class="hero__fdic-text">Federal Deposit Insurance Corporation</span>
    </div>
    <p class="hero__fdic-subtext">California bank deposit products: FDIC-Insured - Backed by the full faith and credit of the U.S. Government</p>

    <!-- Main content -->
    <div class="hero__content">
      <div class="hero__logo-row">
        <div class="logo-icon logo-icon--white">
          <div class="logo-icon__border logo-icon__border--white"></div>
          <span class="logo-icon__letter logo-icon__letter--white">C</span>
        </div>
        <span class="hero__brand">The Circuit bank</span>
      </div>

      <h1 class="hero__title">The best way to pay.</h1>

      <button class="btn btn--white">Apply for a card</button>
    </div>
  </section>
</template>

<style lang="scss" scoped>
.hero {
  background: $gradient-hero;
  backdrop-filter: $blur-backdrop;
  -webkit-backdrop-filter: $blur-backdrop;
  display: flex;
  align-items: center;
  justify-content: center;

  &__blur {
    position: absolute;
    width: 215px;
    height: 211px;
    border-radius: 50%;
    filter: blur(65px);

    &--yellow {
      background: rgba(255, 206, 101, 0.8);
      top: 481px;
      left: 443px;
    }

    &--green {
      background: rgba(123, 170, 144, 0.8);
      top: 308px;
      left: 317px;
    }

    &--orange {
      background: #FFAB5E;
      top: 679px;
      left: 653px;
    }

    &--blue {
      background: #C3E9FF;
      filter: blur(92.05px);
      top: 339px;
      left: 606px;
    }

    &--pink {
      background: rgba(255, 109, 169, 0.8);
      top: 303px;
      left: 658px;
    }
  }

  &__deco-c {
    position: absolute;
    font-weight: $fw-bold;
    font-size: 1098.77px;
    line-height: 0.8;
    color: transparent;
    pointer-events: none;
    user-select: none;

    &--1 {
      top: 203px;
      left: -193px;
      background: linear-gradient(106deg, rgba(255,255,255,0.1) 0%, rgba(255,199,100,0.1) 93%);
      -webkit-background-clip: text;
      background-clip: text;
    }

    &--2 {
      top: -140px;
      left: 758px;
      background: linear-gradient(154deg, rgba(255,255,255,0.1) 17%, rgba(241,73,110,0.1) 60%);
      -webkit-background-clip: text;
      background-clip: text;
    }

    &--3 {
      top: 418px;
      left: -285px;
      background: linear-gradient(51deg, rgba(255,255,255,0.1) 43%, rgba(255,200,100,0.1) 70%);
      -webkit-background-clip: text;
      background-clip: text;
    }

    &--4 {
      top: 570px;
      left: 623px;
      background: linear-gradient(124deg, rgba(255,255,255,0.1) 25%, rgba(255,118,80,0.1) 55%);
      -webkit-background-clip: text;
      background-clip: text;
    }
  }

  &__photo {
    position: absolute;
    width: 1668.8px;
    height: 1043px;
    top: -48px;
    left: -113px;
    background: url('/images/hero.svg') center / cover no-repeat;
    opacity: 0.15;
    pointer-events: none;
  }

  &__fdic {
    position: absolute;
    bottom: 263px;
    left: 313px;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  &__fdic-logo {
    width: 68.21px;
    height: 27px;
    object-fit: cover;
  }

  &__fdic-text {
    font-size: $fs-10;
    font-weight: $fw-regular;
    line-height: 1;
    color: $color-white;
  }

  &__fdic-subtext {
    position: absolute;
    bottom: 227px;
    left: 313px;
    font-size: $fs-12;
    font-weight: $fw-regular;
    line-height: 1;
    color: $color-white;
  }

  &__content {
    position: relative;
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 32px;
  }

  &__logo-row {
    display: flex;
    align-items: center;
    gap: 5px;
  }

  &__brand {
    font-size: $fs-36;
    font-weight: $fw-medium;
    line-height: 0.8;
    color: $color-white;
  }

  &__title {
    font-size: $fs-72;
    font-weight: $fw-semibold;
    line-height: 0.8;
    color: $color-white;
    text-align: center;
  }
}

.logo-icon--white {
  .logo-icon__border--white {
    border-color: #EDF2F4;
  }

  .logo-icon__letter--white {
    color: $color-white;
  }
}

.btn--white {
  width: 150px;
  height: 40px;
  border-radius: 1000px;
  background: $color-black;
  color: $color-white;
  font-family: $font-family;
  font-size: $fs-14;
  font-weight: $fw-regular;
  line-height: 0.8;
  display: flex;
  align-items: center;
  justify-content: center;
  border: none;
  transition: opacity 0.3s;

  &:hover {
    opacity: 0.85;
  }
}

.btn--white-detail {
  width: 150px;
  height: 40px;
  border-radius: 1000px;
  background: $color-black;
  color: $color-white;
  border: none;
}
</style>
