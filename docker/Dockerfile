# Two stages: compile ripgrep in a Rust image, ship the binary in a slim Debian image.
FROM public.ecr.aws/docker/library/rust:1.85-bookworm AS build
WORKDIR /src
COPY . .
RUN cargo build --release --locked && strip target/release/rg

FROM public.ecr.aws/docker/library/debian:bookworm-slim
COPY --from=build /src/target/release/rg /usr/local/bin/rg
ENTRYPOINT ["/usr/local/bin/rg"]
