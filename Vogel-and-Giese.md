[Related Work](https://github.com/dsoa-team/dsoa-platform/wiki/Related Work)
# Vogel and Giese
Vogel and Giese propose the use of MDE techniques in order to bear the semantic gap between the concepts found in the problem domain and those found in the solution domain. The core idea is that adaptation managers should be supported by a simple API, which basically embeds the concepts in the problem domain, enabling it to abstract concepts that are _platform-specific_. 

In fact, they propose that this API is built based on various abstract runtime models (referred to as target models), each one focusing on a distinct concern over which the system can be analysed. These abstract models are transformed into a low level model comprising concepts of the solution level (referred to as source model). The source model is supposed to be _causally connected_ to the running system, indicating that changes in the system are reflected on the model and the other way around. In the same way that the source model is synchronized with the running system, target models are synchronized with the source model, guaranteeing that managers will have access to an up-to-date vision of the system. To implement their ideas, they developed a transformation engine based on the Eclipse Modeling Framework(EMF) and Triple Graph Grammar (TGG). 

A very interesting aspect concerning this approach is that it enables changing platform related aspects while keeping adaptation managers free from this kind of impact.

# References
1. [Incremental Model Synchronization for Efficient Run-Time Monitoring] (http://ceur-ws.org/Vol-509/paper_8.pdf)
2. [Adaptation and Abstract Runtime Models](https://www.hpi.uni-potsdam.de/giese/misc/publications/pdf/VG10_p39-vogel.pdf)