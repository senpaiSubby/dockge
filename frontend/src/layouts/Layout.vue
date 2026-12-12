<template>
    <div :class="classes">
        <div v-if="! $root.socketIO.connected && ! $root.socketIO.firstConnect" class="lost-connection">
            <div class="container-fluid">
                {{ $root.socketIO.connectionErrorMsg }}
                <div v-if="$root.socketIO.showReverseProxyGuide">
                    {{ $t("reverseProxyMsg1") }} <a href="https://github.com/louislam/uptime-kuma/wiki/Reverse-Proxy" target="_blank">{{ $t("reverseProxyMsg2") }}</a>
                </div>
            </div>
        </div>

        <!-- Desktop header -->
        <header v-if="! $root.isMobile" class="app-header">
            <div class="header-inner">
                <router-link to="/" class="brand">
                    <img v-if="$root.info.appIcon" class="app-icon" width="26" height="26" :src="$root.info.appIcon" alt="" />
                    <object v-else class="app-icon" width="26" height="26" data="/icon.svg" />
                    <span class="title">{{ $root.appName }}</span>
                </router-link>

                <nav v-if="$root.loggedIn" ref="tabs" class="header-tabs">
                    <router-link to="/" class="header-tab" :class="{ active: isHomeActive }">
                        <font-awesome-icon icon="home" /> <span class="tab-label">{{ $t("home") }}</span>
                    </router-link>

                    <router-link to="/console" class="header-tab">
                        <font-awesome-icon icon="terminal" /> <span class="tab-label">{{ $t("console") }}</span>
                    </router-link>

                    <span class="tab-indicator" :style="indicatorStyle"></span>
                </nav>

                <div class="header-spacer"></div>

                <a v-if="hasNewVersion" target="_blank" href="https://github.com/Facinorous-420/dockge/releases" class="btn btn-sm btn-warning update-btn">
                    <font-awesome-icon icon="arrow-alt-circle-up" /> {{ $t("newUpdate") }}
                </a>

                <div class="header-actions">
                    <button type="button" class="icon-btn" :title="$t('Appearance')" :aria-label="$t('Appearance')" @click="toggleTheme">
                        <font-awesome-icon :icon="$root.isDark ? 'sun' : 'moon'" />
                    </button>

                    <div v-if="$root.loggedIn" class="dropdown dropdown-profile-pic">
                        <button type="button" class="profile-btn" data-bs-toggle="dropdown" aria-expanded="false">
                            <span class="profile-pic">{{ $root.usernameFirstChar }}</span>
                            <font-awesome-icon icon="angle-down" class="chevron" />
                        </button>

                        <!-- Header's Dropdown Menu -->
                        <ul class="dropdown-menu dropdown-menu-end">
                            <!-- Username -->
                            <li>
                                <i18n-t v-if="$root.username != null" tag="span" keypath="signedInDisp" class="dropdown-item-text">
                                    <strong>{{ $root.username }}</strong>
                                </i18n-t>
                                <span v-if="$root.username == null" class="dropdown-item-text">{{ $t("signedInDispDisabled") }}</span>
                            </li>

                            <li><hr class="dropdown-divider"></li>

                            <!-- Functions -->

                            <!--<li>
                                <router-link to="/registry" class="dropdown-item" :class="{ active: $route.path.includes('settings') }">
                                    <font-awesome-icon icon="warehouse" /> {{ $t("registry") }}
                                </router-link>
                            </li>-->

                            <li>
                                <button class="dropdown-item" @click="scanFolder">
                                    <font-awesome-icon icon="arrows-rotate" /> {{ $t("scanFolder") }}
                                </button>
                            </li>

                            <li>
                                <router-link to="/settings/general" class="dropdown-item" :class="{ active: $route.path.includes('settings') }">
                                    <font-awesome-icon icon="cog" /> {{ $t("Settings") }}
                                </router-link>
                            </li>

                            <li>
                                <button class="dropdown-item" @click="$root.logout">
                                    <font-awesome-icon icon="sign-out-alt" />
                                    {{ $t("Logout") }}
                                </button>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </header>

        <main>
            <div v-if="$root.socketIO.connecting" class="container mt-5">
                <h4>{{ $t("connecting...") }}</h4>
            </div>

            <router-view v-if="$root.loggedIn" />
            <Login v-if="! $root.loggedIn && $root.allowLoginDialog" />
        </main>
    </div>
</template>

<script>
import Login from "../components/Login.vue";
import { compareVersions } from "compare-versions";
import { ALL_ENDPOINTS } from "../../../common/util-common";

export default {

    components: {
        Login,
    },

    data() {
        return {
            // Position of the sliding underline under the active header tab (UI only)
            indicator: {
                left: 0,
                width: 0,
            },
        };
    },

    computed: {

        // Theme or Mobile
        classes() {
            const classes = {};
            classes[this.$root.theme] = true;
            classes["mobile"] = this.$root.isMobile;
            return classes;
        },

        hasNewVersion() {
            if (this.$root.info.latestVersion && this.$root.info.version) {
                return compareVersions(this.$root.info.latestVersion, this.$root.info.version) >= 1;
            } else {
                return false;
            }
        },

        // "/" is a prefix of every route, so mark Home active everywhere except the console.
        isHomeActive() {
            return !this.$route.path.startsWith("/console");
        },

        indicatorStyle() {
            return {
                transform: `translateX(${this.indicator.left}px)`,
                width: `${this.indicator.width}px`,
                opacity: this.indicator.width ? 1 : 0,
            };
        },

    },

    watch: {
        "$route.path"() {
            this.$nextTick(this.updateIndicator);
        },

        "$root.loggedIn"() {
            this.$nextTick(this.updateIndicator);
        },
    },

    mounted() {
        window.addEventListener("resize", this.updateIndicator);
        this.$nextTick(this.updateIndicator);
    },

    beforeUnmount() {
        window.removeEventListener("resize", this.updateIndicator);
    },

    methods: {
        scanFolder() {
            this.$root.emitAgent(ALL_ENDPOINTS, "requestStackList", (res) => {
                this.$root.toastRes(res);
            });
        },

        /**
         * Flip between light and dark. Settings > Appearance still offers Auto.
         * @returns {void}
         */
        toggleTheme() {
            this.$root.userTheme = this.$root.isDark ? "light" : "dark";
        },

        /**
         * Move the header underline to the active tab
         * @returns {void}
         */
        updateIndicator() {
            const active = this.$refs.tabs?.querySelector(".header-tab.active");
            if (!active) {
                this.indicator = {
                    left: 0,
                    width: 0,
                };
                return;
            }
            this.indicator = {
                left: active.offsetLeft,
                width: active.offsetWidth,
            };
        },
    },

};
</script>

<style lang="scss" scoped>
@import "../styles/vars.scss";

// Sticky 56px header, content centred like the page container.
.app-header {
    position: sticky;
    top: 0;
    z-index: 1020;
    height: 56px;
    margin-bottom: 20px;
    background-color: color-mix(in srgb, var(--background) 88%, transparent);
    backdrop-filter: saturate(140%) blur(8px);
    border-bottom: 1px solid var(--border);
}

.header-inner {
    display: flex;
    align-items: center;
    gap: 16px;
    height: 100%;
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 16px;
}

.brand {
    display: flex;
    align-items: center;
    gap: 10px;
    text-decoration: none;
    color: var(--foreground);
    flex-shrink: 0;

    .app-icon {
        width: 26px;
        height: 26px;
        object-fit: contain;
        pointer-events: none;
    }

    .title {
        font-size: 15px;
        font-weight: 600;
        letter-spacing: -0.01em;
    }
}

.header-tabs {
    position: relative;
    display: flex;
    align-items: stretch;
    align-self: stretch;
    gap: 4px;
    margin-left: 12px;
}

.header-tab {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 0 10px;
    font-size: 13px;
    font-weight: 500;
    color: var(--muted-foreground);
    text-decoration: none;
    transition: color 0.15s ease;

    svg {
        font-size: 13px;
    }

    &:hover,
    &.active {
        color: var(--foreground);
    }
}

.tab-indicator {
    position: absolute;
    left: 0;
    bottom: -1px;
    height: 2px;
    border-radius: 2px;
    background-color: var(--primary);
    transition: transform 0.24s var(--ease-out), width 0.24s var(--ease-out), opacity 0.15s ease;
    pointer-events: none;
}

.header-spacer {
    flex: 1;
}

.header-actions {
    display: flex;
    align-items: center;
    gap: 4px;
}

// 32px ghost icon buttons
.icon-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 32px;
    height: 32px;
    padding: 0;
    border: 0;
    border-radius: var(--radius-sm);
    background: transparent;
    color: var(--muted-foreground);
    transition: background-color 0.15s ease, color 0.15s ease;

    &:hover {
        background-color: var(--accent);
        color: var(--foreground);
    }
}

.update-btn {
    flex-shrink: 0;
}

.lost-connection {
    padding: 8px 12px;
    background-color: color-mix(in srgb, var(--destructive) 10%, var(--background));
    border-bottom: 1px solid color-mix(in srgb, var(--destructive) 30%, transparent);
    color: var(--destructive);
    font-size: 13px;
    position: fixed;
    width: 100%;
    z-index: 99999;

    a {
        color: inherit;
        text-decoration: underline;
    }
}

main {
    min-height: calc(100vh - 160px);
}

// Profile button with dropdown
.dropdown-profile-pic {
    user-select: none;

    .profile-btn {
        display: flex;
        align-items: center;
        gap: 6px;
        height: 32px;
        padding: 0 8px 0 4px;
        border: 0;
        border-radius: var(--radius-sm);
        background: transparent;
        color: var(--muted-foreground);
        cursor: pointer;
        transition: background-color 0.15s ease, color 0.15s ease;

        &:hover, &[aria-expanded="true"] {
            background-color: var(--accent);
            color: var(--foreground);
        }

        .chevron {
            font-size: 11px;
        }
    }

    .dropdown-menu {
        min-width: 200px;
        margin-top: 6px !important;

        .dropdown-item-text {
            display: block;
            font-size: 13px;
            padding: 6px 10px 8px;
            color: var(--muted-foreground);

            strong {
                color: var(--foreground);
                font-weight: 600;
            }
        }

        .dropdown-divider {
            margin: 4px 0;
        }

        .dropdown-item svg {
            width: 14px;
            color: var(--muted-foreground);
        }
    }

    .profile-pic {
        display: flex;
        align-items: center;
        justify-content: center;
        color: var(--primary-foreground);
        background-color: var(--primary);
        width: 24px;
        height: 24px;
        border-radius: 9999px;
        font-weight: 600;
        font-size: 11px;
    }
}

// Narrow screens: icons only in the tabs, keep brand mark + actions.
@media (max-width: 640px) {
    .header-inner {
        gap: 8px;
    }

    .brand .title,
    .tab-label {
        display: none;
    }

    .header-tabs {
        margin-left: 0;
    }
}
</style>
