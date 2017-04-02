Decide between EBS-backed and instance store-backed.
EBS starts faster, costs a bit more, storage stays around.

1. Start with the standard Ubuntu AMI
2. Add Nginx, unless there's an AMI that comes with it (probably is)
2. Add `pdftk` -- Packer, or just do it manually since we'll use the AMI going forward?