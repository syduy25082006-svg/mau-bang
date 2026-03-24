<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hệ thống Quản lý Danh sách Sinh viên</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
</head>
<body class="bg-gray-100 min-h-screen p-8">

    <div class="max-w-4xl mx-auto bg-white shadow-lg rounded-lg overflow-hidden">
        <div class="bg-blue-600 p-6 text-white">
            <h1 class="text-2xl font-bold uppercase tracking-wide">Quản lý Sinh viên</h1>
            <p class="text-blue-100 text-sm opacity-80 mt-1">Hệ thống đồng bộ dữ liệu theo hình mẫu</p>
        </div>

        <div class="p-6">
            <div class="flex flex-wrap justify-between items-center mb-8 gap-4 bg-blue-50 p-4 rounded-lg border border-blue-100">
                <div class="space-y-1">
                    <p class="text-sm font-medium text-blue-800 italic">• Bước 1: Tải mẫu bảng Excel</p>
                    <p class="text-sm font-medium text-blue-800 italic">• Bước 2: Nhập STT - Tên - MSV</p>
                </div>
                
                <div class="flex gap-3">
                    <button onclick="exportToExcel()" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded shadow transition flex items-center">
                        <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg>
                        Tải file mẫu
                    </button>

                    <label class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded shadow transition cursor-pointer flex items-center">
                        <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor
