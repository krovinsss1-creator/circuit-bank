<template>
  <header class="header">
    <div class="header__inner">
      <div class="header__left">
        <div class="header__logo">
          <div class="logo-icon">
            <div class="logo-icon__border"></div>
            <span class="logo-icon__letter">C</span>
          </div>
          <span class="header__brand">The Circuit bank</span>
        </div>
        <nav class="header__nav">
          <a href="#" class="header__nav-link">Card</a>
          <a href="#" class="header__nav-link">App</a>
          <a href="#" class="header__nav-link">Cashback</a>
          <a href="#" class="header__nav-link">Save</a>
          <a href="#" class="header__nav-link">Invest</a>
          <a href="#" class="header__nav-link">FAQ</a>
        </nav>
      </div>
      <div class="header__actions">
        <button class="btn btn--outline">Login in</button>
        <button class="btn btn--filled">Sign up</button>
      </div>
    </div>
  </header>
</template>

<style lang="scss" scoped>
.header {
  position: fixed;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100%;
  max-width: $page-width;
  height: $header-height;
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(150px);
  -webkit-backdrop-filter: blur(150px);
  z-index: 100;

  &__inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 100%;
    padding: 0 120px;
  }

  &__left {
    display: flex;
    align-items: center;
    gap: 87px;
  }

  &__logo {
    display: flex;
    align-items: center;
    gap: 5px;
  }

  &__brand {
    font-size: $fs-36;
    font-weight: $fw-medium;
    line-height: 0.8;
    color: $color-black;
    white-space: nowrap;
  }

  &__nav {
    display: flex;
    align-items: center;
    gap: 60px;
  }

  &__nav-link {
    font-size: $fs-16;
    font-weight: $fw-regular;
    line-height: 0.8;
    color: $color-black;
    transition: opacity 0.2s;

    &:hover {
      opacity: 0.7;
    }
  }

  &__actions {
    display: flex;
    align-items: center;
    gap: 15px;
  }
}

.logo-icon {
  position: relative;
  width: 32px;
  height: 29.77px;
  display: flex;
  align-items: center;
  justify-content: center;

  &__border {
    position: absolute;
    width: 29.77px;
    height: 29.77px;
    border: 1.49px solid $color-black;
    border-radius: 6.7px;
    top: 0;
    left: 2.23px;
  }

  &__letter {
    position: relative;
    z-index: 1;
    font-size: 37.5px;
    font-weight: $fw-light;
    line-height: 0.8;
    color: $color-black;
  }
}

.btn {
  width: 120px;
  height: 40px;
  border-radius: 1000px;
  font-family: $font-family;
  font-size: $fs-14;
  font-weight: $fw-regular;
  line-height: 0.8;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;

  &--outline {
    background: transparent;
    border: 1px solid $color-dark;
    color: $color-dark;

    &:hover {
      background: $color-dark;
      color: $color-white;
    }
  }

  &--filled {
    background: $color-dark;
    color: $color-white;
    border: 1px solid $color-black;

    &:hover {
      opacity: 0.85;
    }
  }
}
</style>
