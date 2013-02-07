h1. How is Dynalink licensed

Dynalink is Open Source software that is dually licensed under both Apache 2.0 and 3-clause BSD license. Anybody using the library can do so under either one of these two licenses at their own discretion. When you choose one of these two licenses, only the chosen one applies to you, the other one does not.

h1. Which license is preferred?

If you can, you should use Dynalink under the Apache 2.0 license, as it contains additional explicit grants with regard to patent licenses that should give any licensee extra peace of mind when compared to the BSD license.

h1. If Apache is preferred, why is there BSD license as well?

In short, because I wanted to allow it to be incorporated into OpenJDK. OpenJDK is GPLv2 licensed, and Apache 2.0 license is not compatible with GPLv2 (specifically because of Apache license's patent provisions). If you need to integrate Dynalink into other work licensed under GPLv2, choose the BSD license. In most other cases (including integrating into GPLv3 licensed work, as Apache 2.0 is compatible with GPLv3), choose the Apache license.
