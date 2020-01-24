結論を先に言うと、同じ。
v-model は、v-on & v-bind をまとめて書くためのもの。

①と②と同じ。
①<input v-model="searchText">
②<input :value="searchText" @change="searchText = $event.target.value">