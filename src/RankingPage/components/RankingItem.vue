<!---->
<script setup>
import { Bar } from 'vue-chartjs';

defineProps({
    course:         { type: Object, required: true },
    maxTotalPeople: { type: Number, default: 1 },
});
</script>

<template>
    <tr>
        <td class="rank">{{ course.rank }}</td>
        <td class="area" :title="course.name">{{ course.area }}</td>
        <td class="input-cell">{{ course.name }}</td>

        <td class="col-total-people">
            <div class="bar-cell">  
                <div class="bar" :style="{ width: (course.totalPeople / maxTotalPeople * 100) + '%' }"></div>
                <div class="bar-label">{{ course.totalPeople }}</div>
            </div>
        </td>
        <td class="col-h-count">{{ course.hCount }}</td>
        <td class="col-group-count">{{ course.groupCount }}</td>
        <td class="col-b-count">{{ course.bCount || 0 }}</td>
        <td class="th-18h">{{ course['18h'] || 0 }}</td>
        <td class="sns">{{ course.sns }}</td>
    </tr>
</template>

<style scoped>
.rank, .area, .col-total-people, .col-h-count, .col-group-count, .col-b-count, .th-18h, .sns, .input-cell {
    text-align: center;
    background-color: #e9eceb;
    border: 1.5px solid #ccc;
}

.bar-cell {
    position: relative;
    display: flex;
    align-items: center;
    height: 22px;
}

.bar {
    position: absolute;
    top: 0;
    left: 0;
    height: 100%;
    background: #0ea078;
    opacity: 0.7;
    transition: width 0.3s ease;
}

.bar-label {
    position: absolute;
    width: 100%;
    text-align: center;
    line-height: 22px;
    font-size: 12px;
    font-weight: bold;
    color: #1a1a1a;
}
</style>
