FROM internetsystemsconsortium/bind9:9.18

# Vulnerable-by-design config and zone data for corp.lab.
COPY named.conf /etc/bind/named.conf
COPY zones/ /etc/bind/zones/

EXPOSE 53/tcp 53/udp

# The base image's ENTRYPOINT is already ["/usr/sbin/named","-u","bind"], so
# CMD supplies only arguments. -f runs named in the foreground (so the container
# stays up) while honouring the config's logging{} block — which routes the
# query log to stderr for `docker compose logs dns`. (-g would override that
# block and leave the queries category with no channel.)
CMD ["-f", "-c", "/etc/bind/named.conf"]
