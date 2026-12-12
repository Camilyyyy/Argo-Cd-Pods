FROM mongo-express:1.0.2-20@sha256:30fc6333779340217c6a2bc0bc3cd53aa46028ab8fc6caef41bd00bf0faacf53
ARG RELEASE
RUN case "$RELEASE" in v1|v2|v2-fault) ;; *) exit 1 ;; esac \
    && printf '%s\n' "$RELEASE" > build/rollout-version.txt \
    && if [ "$RELEASE" != v2-fault ]; then printf 'ok\n' > build/rollout-check.txt; fi
