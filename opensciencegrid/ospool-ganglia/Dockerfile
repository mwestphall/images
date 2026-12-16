# Specify the opensciencegrid/software-base image tag
ARG BASE_OS=el9
ARG BASE_OSG_SERIES=25
ARG BASE_YUM_REPO=release

# has to be el8 for a working ganglia/php combination
FROM opensciencegrid/software-base:$BASE_OSG_SERIES-$BASE_OS-$BASE_YUM_REPO

# has to be redefined for use in the RUN stages
ARG BASE_YUM_REPO

# has to be redefined for use in the RUN stages
ARG BASE_YUM_REPO

RUN dnf -y distro-sync && \
    dnf -y install \
      epel-release && \
    dnf -y install \
      bc \
      ganglia-gmetad \
      ganglia-gmond \
      ganglia-web \
      git \
      httpd \
      lsof \
      php-fpm \
      python3-pip \
      rrdtool \
      vim \
      wget \
      lrzsz \
    && \
    dnf -y clean all && \
    mkdir -p /run/php-fpm

# Pull HTCondor from the proper repo. For "release" we need to use
# osg-upcoming-testing to meet the patch tuesday requirements.
RUN if [[ $BASE_YUM_REPO = release ]]; then \
      dnf -y --enablerepo=osg-upcoming-testing install condor; \
    else \
      dnf -y install condor; \
    fi

COPY condor_master_wrapper /usr/sbin/
RUN chmod 755 /usr/sbin/condor_master_wrapper
COPY 10-htcondor.conf /etc/supervisord.d/

# Setup condor_metricd for OSPool Monitoring
COPY 50-metricd.conf /etc/condor/config.d/
# .... note: the below ganglia.d/ copy will also copy all subdirs
COPY metrics.d/ /etc/condor/metrics.d/
# Setup condor_ganglid for HTCondor CE Dashboard work
COPY 51-metricd-ce-dashboards.conf /etc/condor/config.d/

# Setup condor_gangliad for monitoring GPU usage in Icecube and IGWN pools
COPY 52-metricd-icecube /etc/condor/config.d/
COPY 53-metricd-igwn /etc/condor/config.d/

COPY 50-ospool-config.sh /etc/osg/image-init.d/
