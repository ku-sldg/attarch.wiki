Okay, so begins our first day of remote work.

1. We gained access to the cluster resources.
    Turns out we just needed an admin to add us to the cluster group.
    To connect to the KU vpn, we needed to update our password.
    We can perhaps use the cluster to compile linux kernels or query scimag

2. Investigate linux 5.4
    We just began compiling it.
    The introspection faults on kernel module measurement; address translations are wrong
    We're going to want to scrape more and do more related tests.
    We worked for about 30 minutes on this and noticed some differences in virt_to_phys, namely
        PAGE_OFFSET and is_lm_address have changed

3. Init the attarch wiki
    This is an effort to have "graceful" documentation.
    It will also help us track our software development time via "DevLogs"


DISSERTATION WORK: 30 minutes